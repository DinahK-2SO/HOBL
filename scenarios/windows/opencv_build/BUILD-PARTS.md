# Compare OpenCV Release build parts on Windows and macOS

Use this diagnostic for OpenCV [5.x `8b5e515`](https://github.com/opencv/opencv/commit/8b5e51541d6ae89aa8a122558d86cec67301eeca)
and `aligned_workload`. Three Windows rows against two Mac rows give six comparisons, not one pooled Mac baseline.
Use the **same host checkout/stamp** on both devices. A timing difference between devices is not a compiler-only effect.

## Run five separate rows

Use one Windows device and one verified working volume for the three Windows rows. Replace `C-NTFS` in all three
if another approved fixed volume is selected. Use one Mac, APFS, the same source, Release workload, loop counts and
statistic. Preserve the native generator, architecture and compiler; the Windows LLVM row means **clang-cl**.
Choose the same power state and cache policy, rotate same-device row order on repeats, and avoid concurrent jobs on one device.

Each line is one complete HOBL parameter field. The initial setting collects one diagnostic sample, not a repeatability claim.

```text
global:module_name=cv5_mm opencv_build:opencv_version=8b5e51541d6ae89aa8a122558d86cec67301eeca opencv_build:build_config=aligned_workload opencv_build:build_tool=msbuild opencv_build:compiler=msvc opencv_build:workspace_volume=C-NTFS opencv_build:warmup_loops=1 opencv_build:loops=3 opencv_build:part_loops=1 opencv_build:summary_stat=median
global:module_name=cv5_nm opencv_build:opencv_version=8b5e51541d6ae89aa8a122558d86cec67301eeca opencv_build:build_config=aligned_workload opencv_build:build_tool=ninja opencv_build:compiler=msvc opencv_build:workspace_volume=C-NTFS opencv_build:warmup_loops=1 opencv_build:loops=3 opencv_build:part_loops=1 opencv_build:summary_stat=median
global:module_name=cv5_nc opencv_build:opencv_version=8b5e51541d6ae89aa8a122558d86cec67301eeca opencv_build:build_config=aligned_workload opencv_build:build_tool=ninja opencv_build:compiler=clang-cl opencv_build:workspace_volume=C-NTFS opencv_build:warmup_loops=1 opencv_build:loops=3 opencv_build:part_loops=1 opencv_build:summary_stat=median
global:module_name=cv5_ma mac_opencv_build:opencv_version=8b5e51541d6ae89aa8a122558d86cec67301eeca mac_opencv_build:build_config=aligned_workload mac_opencv_build:build_tool=make mac_opencv_build:compiler=apple-clang mac_opencv_build:workspace_volume=APFS mac_opencv_build:warmup_loops=1 mac_opencv_build:loops=3 mac_opencv_build:part_loops=1 mac_opencv_build:summary_stat=median
global:module_name=cv5_na mac_opencv_build:opencv_version=8b5e51541d6ae89aa8a122558d86cec67301eeca mac_opencv_build:build_config=aligned_workload mac_opencv_build:build_tool=ninja mac_opencv_build:compiler=apple-clang mac_opencv_build:workspace_volume=APFS mac_opencv_build:warmup_loops=1 mac_opencv_build:loops=3 mac_opencv_build:part_loops=1 mac_opencv_build:summary_stat=median
```

In addition to the [ordinary scenario prerequisites](README.md#choose-the-source-windows-and-macos), diagnostic DUTs need
a runnable Python 3.8+ interpreter in the **DUT execution account**. Before any Windows warm-up or scored build, the
scenario probes Python on the DUT. If CMake cannot use the normal interpreter or finds a shim, it tries the existing
pyenv-win selection (`pyenv which python`) and verifies the real `sys.executable`. Diagnostic prep and run use that absolute
executable across RPCs; the probe does not install Python, change PATH or change pyenv's global version. Host reporting Python
is separate. For MSBuild, preflight also asks the selected VS 2022 MSBuild host for its loaded logger contract,
compiles the logger with the Windows .NET Framework C# compiler, and checks that this host actually records a task.
The host executable and its managed assembly need not share a directory. Windows diagnostic runs also use the existing .NET Framework C# compiler for the CPU observer. No profiler installation, privileged trace or patch to OpenCV is needed.
Allow disk space for a second build tree. With `part_loops=0` (the default) no additional tree or Python-on-DUT dependency is required.

The original uninstrumented loops finish first; only the clean Release build command supplies their seconds.
On this branch, the Windows `aligned_workload` MSBuild + MSVC row uses the CI shared scheduling
configuration: both the project limit and `MultiProcMaxCount` use the prepared logical CPU count,
and `MultiProcCL`, `EnforceProcessCountAcrossBuilds`, and `EnableClServerMode` are enabled.
The scored and native diagnostic builds use the same settings. MSBuild always
uses a separate single-file replay for compiler CPU: it disables batching, `/MP`
and compiler-server reuse. Its per-file wall and CPU times are not native tuned
batch times. Ninja and Make observe the compiler command in their diagnostic build.
The diagnostic then configures a different build directory, checks source/tool/product identities and runs `part_loops` extra
clean builds with the same version-program check. Increase `part_loops` equally on all rows for repeated part timings. Each MSBuild
diagnostic round needs **one more** clean build for file attribution. The extra time is outside the OpenCV score but inside
the overall HOBL scenario: do not use these diagnostic jobs as battery, energy or whole-scenario performance baselines.

## Compare the archives offline

For a separate Windows power-policy A/B experiment, see [Optional PM22 PPM A/B](#optional-pm22-ppm-ab) below.

Keep each complete, extracted passing run together: `.PASS`, scenario CSV and all of `opencv_raw` (both scored and diagnostic
groups). Each scored group contains `parts-index.json` binding the run and diagnostic loop digests. No DUT access is needed.
From this HOBL checkout with Python 3.9+ on the analysis machine, pass the five run folders in **any order**, for example:

```powershell
python -m scenarios.common.opencv_resources.part_compare --output C:\study\parts-report `
    C:\study\win-msbuild-msvc C:\study\win-ninja-msvc C:\study\win-ninja-clang `
    C:\study\mac-make-clang C:\study\mac-ninja-clang
```

For **offline analysis only** the copy boundary is the complete `scenarios/common/opencv_resources` folder. Copy that
folder to local disk, switch to its parent, and replace the module name above with `opencv_resources.part_compare`.
No HOBL service, compiler, extra Python package or network is needed for analysis. Capture uses the native HOBL scenarios.
Use a **new output directory** in approved storage. Old uninstrumented archives, a failing/incomplete group, a changed digest,
a duplicate/missing stack or a mixed loop protocol are not accepted. The part study uses one explicitly verified volume per OS.

| Output | How to read it |
|---|---|
| `all-parts.csv` | Windows seconds, Mac seconds, signed `delta_s = Windows - Mac`, and `delta_pct = 100 * delta_s / Mac`. Positive = Windows slower; negative = Windows faster. The Mac in that row is the denominator. Blank is not zero. File counts are configured occurrences and observed actions per diagnostic loop (semicolon-separated). |
| `cpu-parts.csv` | File CPU and matched-file module CPU in seconds: user, kernel and their total on each side, total CPU difference/percentage, clock, and measured vs. expected action counts. Negative = less Windows CPU; no percentage for a zero Mac denominator. |
| `by-seconds.csv`, `by-percent.csv` | All positive comparable gaps sorted largest first **within each Windows/Mac pair and level**. A tiny Mac time can lead the percentage ranking but matter little in seconds. A zero Mac time gives no percentage; one-sided or unverified file work gets no delta or rank. |
| `stacks.csv`, `timeline.csv` | Run/tool/volume/parallel-limit provenance; individual diagnostic actions with start/end seconds relative to that build, target and normalized source paths. Native and file-replay clocks are separate. |
| `within-device.csv` | Same-device controls from the same five archives: Windows MSBuild vs Ninja at fixed MSVC, Windows MSVC vs clang-cl at fixed Ninja, and Mac Make vs Ninja at fixed Apple Clang. Deltas use the named reference, not the other device. |

Each part is totaled **within each measured diagnostic loop** first. Then take the selected median or mean on each
device separately and compare those two values; individual loop percentages are not averaged. Warm-ups never enter the score.

**Elapsed time vs. accumulated work.** `scored wall` is the uninstrumented reference. `diagnostic wall` and `wall partition`
use the instrumented build with native batching. Each instant is counted once: compile only, link/archive only, both, other
observed, or no observed action. The last bucket includes uninstrumented work and observer/driver overhead, not proven idle time.
The buckets add up within a round; medians of separate buckets need not add to the median wall time.

`stage work` sums observed compile, static archive, link and custom action durations. `product work` groups link/archive by
target. `target compile work` describes the generator's grouping; `module work` groups compiler inputs by their source directory
even inside `opencv_world`. See both **all observed** work and the sum over **matched files only**. Source matching uses
root-relative path, language, occurrence count and, where applicable, generated-content hashes. Compiler flags, SDKs and
preprocessed inputs can still differ; inspect the [archived compile groups](README.md#compare-the-same-work).
Work seconds overlap and include waits; they are neither CPU seconds nor seconds of critical-path delay.

Make and Ninja time their compile/link/custom rule commands, including archive creation and indexing; the Python launcher adds
diagnostic overhead. MSBuild records selected C++ task intervals, which also include task setup. A multi-source CL task remains
one task in the native timeline. For file timings only, the second build makes the existing object filenames explicit so MSBuild
can issue separate CL tasks; it verifies the source membership and **never divides batch time by the file count**. Residual batches
or unmapped inputs stay unassigned. Different backends can expose different custom work; do not treat missing events as zero.

### Per-file CPU seconds

Use `part_loops=1` or more on both platforms. In each `parts_<loop>_actions.json`,
single-source compile events with `cpu_status="measured"` carry integer
`cpu.user_us` and `cpu.kernel_us` in microseconds. Add them for total CPU;
do not use `end-start`. Two busy threads can consume two CPU seconds in one
elapsed second; waiting time is not CPU. Linking and non-compiler tasks are
not charged to source files.

* **Windows Ninja:** each launched compile command starts in its own Windows
  Job Object before it can create children. Kernel accounting covers that
  command and its in-job descendants, not the recorder or sibling builds.
* **Windows MSBuild/MSVC:** use `file_pass.events` and its `cpu_method`, not
  the native task stream. The ordinary CL task in the replay invokes the same
  prepared compiler via an accounting proxy. The observer accepts only one
  enclosed invocation in one single-source CL task of the same project.
  Ambiguous matches, assembler tasks and remaining batches get no assigned CPU.
* **macOS Ninja/Make:** a fresh launcher per compile reads `RUSAGE_CHILDREN`
  before and after the command. This includes the driver and its waited-for
  children, not concurrent sibling compilations or the launcher itself.

These are local compiler-command costs. Work done in an already running
external daemon, remote cache or other shared service is outside that process
tree. Use local compilers without off-process caches for comparisons. Windows
does not publish a partial total if descendants are still live at driver exit.
No CPU is reconstructed from wall-only archives. Missing coverage in any loop
blanks that side's file total and the affected matched-module total; genuine
measured zeroes remain numeric. Module CPU sums the matched file actions
inside each loop **before** summarizing. It is not whole-build CPU or delay.

To compare just one Windows scenario with one Mac scenario, rather than a
five-stack matrix, pass the two fresh passing archives in that order:

```powershell
python -m scenarios.common.opencv_resources.part_compare --cpu-pair --output C:\study\cpu-pair C:\study\win-run C:\study\mac-run
```

Start with wall partitions, then look at large matched module/file gaps in seconds **and** percentages. Confirm a repeatable
candidate with its real compiler command and an uninstrumented full build. For a shortlisted translation unit, keep its
defines, includes, PCH and optimization settings; use [MSVC Build Insights](https://learn.microsoft.com/cpp/build-insights/reference/sdk/event-table)
or Apple Clang's `-ftime-trace` if supported by that device and toolset. Those events have different definitions: do not
subtract them as equivalent compiler passes. For an arbitrary code block, alternate equivalent A/B source variants with
an A/A noise control. Neither per-line times nor the build dependency critical path are derived from this report.

## Optional PM22 PPM A/B

The five baseline rows above are unchanged. This branch includes the opt-in Windows tool from
[microsoft/HOBL#255](https://github.com/microsoft/HOBL/pull/255) at
[`64d7149`](https://github.com/microsoft/HOBL/commit/64d714979fdad7b92f180a01559ee99c9cab01d3),
with a corrected short-thread GUID and separate scheme/overlay recovery. Use the same host checkout for both arms.
Copy **one** Windows build row twice into separate approved AC runs, give the two rows different
`global:module_name` values (for example `cv5_mm_a` and `cv5_mm_b`), and append the respective parameter line:

```text
global:tools=+power_mode power_mode:mode="best performance"
global:tools=+power_mode power_mode:mode="best performance" global:tools=+ppm_tune
```

The first line is A (Best Performance, no tuning); the second is B (same mode plus PPM).
`+` appends to the normal tool list. On a dedicated PM22 window, keep source, toolchain,
volume, cache and loops fixed, avoid concurrent DUT users and alternate order across repeats.
Keep this comparison separate from the five-stack matrix. The tool does nothing on Mac.

B requests `ppm_tune:cp_min_cores=100 ppm_tune:epp=0 ppm_tune:sched_policy=2` by default.
These are a **combined AC treatment**, not a parking-only test; the three parameters may be overridden.
Before accepting a B sample, check `PPM BEFORE`, `PPM FINAL` and `PPM RESTORED` in the log and
the paired `ppm_*.txt` (base and Best Performance overlay values) and `parked_*.txt` snapshots
in the result's `ppm_tune` directory. Snapshots do not establish continuous parking or CPU use.

The helper changes only pre-existing AC values. It preserves inherited/absent overlay entries,
restores each layer's **own** original values, and verifies readback; it does not install tools,
reboot, or write DC indices. On partial failure it attempts rollback. The recovery journal
`ppm_tune_saved_state.json` in the DUT executable directory is separate from results and survives
their cleanup. If restoration fails, keep the journal, stop the experiment and use HOBL cleanup or
the staged `ppm_tune.ps1 -Action Restore` on that same DUT before any new run. Do not start a
baseline or delete the journal to work around an incomplete restore.
