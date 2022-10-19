UTP shipping in Android Studio.

- Understand UTP architecture
- Build UTP
- Run test with UTP successfully
- Refactor/extract UTP for stand alone client

> gradlew
-Pandroid.experimental.androidTest.useUnifiedTestPlatform=true
device-nameBuildVariantAndroidTest

![image](https://user-images.githubusercontent.com/1173057/132999892-39fcc0f3-e2e0-456c-a56b-40d5b6c31a0e.png)


https://developer.android.com/studio/preview/features/

Android studio ships with `utp.jar` that defines 5 files

1. TaskOutputProcessorListener.java
0. TaskOutputProcessor.java
0. GradleAndroidProjectResolverExtension.java
0. TaskOutputLineProcessor.java
0. TaskOutputProcessorKt.java



---


- https://android.googlesource.com/platform/tools/base/
- https://android.googlesource.com/platform/tools/base/+log/refs/heads/mirror-goog-studio-main
- https://github.com/Flank/mirror-goog-studio-main/blob/ca80154e35b80e5c6757e6575a3e6157ca959c8a/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/utp/UtpDependencyUtils.kt
- https://github.com/Flank/mirror-goog-studio-main/tree/mirror-goog-studio-main/utp

Clone repo and checkout the `mirror-goog-studio-main` branch. Use bfg to remove files larger than the GitHub 100MB limit. Run bfg twice to remove all files. 

```bash
$ git clone https://android.googlesource.com/platform/tools/base
$ git checkout mirror-goog-studio-main
$ rm profiler/native/trace_processor_daemon/testdata/tank.trace
$ git add profiler/native/trace_processor_daemon/testdata/tank.trac
$ git commit -m "remove file"
$ wget https://repo1.maven.org/maven2/com/madgag/bfg/1.14.0/bfg-1.14.0.jar
$ java -jar bfg-1.14.0.jar --strip-blobs-bigger-than 50M 
$ git reflog expire --expire=now --all && git gc --prune=now --aggressive
$ git push --set-upstream origin mirror-goog-studio-main
```

prebuilt jars

```
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-device-provider-gradle/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-device-provider-local/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-driver-instrumentation/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-test-plugin-host-device-info/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-test-plugin-host-retention/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/android-test-plugin/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/core-proto/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/core/0.0.8-alpha02:jar",
        "//prebuilts/tools/common/m2/repository/com/google/testing/platform/launcher/0.0.8-alpha02:jar",
```

Mirror

```
git clone --mirror https://android.googlesource.com/platform/tools/base

git remote update

git push --mirror git@github.com:bootstraponline/mirror-goog-studio-main.git
```

- https://android.googlesource.com/platform/tools/base/

- https://github.com/Flank/android-studio-base/tree/master/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing

- https://android.googlesource.com/platform/tools/base/+/refs/heads/mirror-goog-studio-main/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/

- https://android.googlesource.com/platform/tools/base/+log/refs/heads/mirror-goog-studio-main/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/utp

```
build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/utp/UtpDependencyUtils.kt
70:    UtpDependency.values().forEach { nitrogenDependency ->
71:        project.configurations.maybeCreate(nitrogenDependency.configurationName).apply {
78:                nitrogenDependency.configurationName,
79:                nitrogenDependency.mavenCoordinate())
```

```java

/**
 * A work action that runs UTP in an external java process.
 */
abstract class RunUtpWorkAction : WorkAction<RunUtpWorkParameters> {

    private val logger = Logging.getLogger(RunUtpWorkAction::class.java)

    @get:Inject
    abstract val execOperations: ExecOperations

    override fun execute() {
        val javaProcessExecutor = GradleJavaProcessExecutor {
            execOperations.javaexec(it)
        }
        val javaProcessInfo = ProcessInfoBuilder().apply {
            setClasspath(parameters.launcherJar.asFile.get().absolutePath)
            setMain(UtpDependency.LAUNCHER.mainClass)
            addArgs(parameters.coreJar.asFile.get().absolutePath)
            addArgs("--proto_config=${parameters.runnerConfig.asFile.get().absolutePath}")
            addArgs("--proto_server_config=${parameters.serverConfig.asFile.get().absolutePath}")
            addJvmArg("-Djava.util.logging.config.file=${
                parameters.loggingProperties.asFile.get().absolutePath}")
        }.createJavaProcess()

        javaProcessExecutor.execute(
            javaProcessInfo,
            LoggedProcessOutputHandler(LoggerWrapper(logger))).apply {
            rethrowFailure()
        }
    }
```

```java
    // A UTP launcher jar file to run.
    val launcherJar: RegularFileProperty

    // A UTP core jar file.
    val coreJar: RegularFileProperty

    // A UTP runner config binary proto file to be passed into the launcher.
    val runnerConfig: RegularFileProperty

    // A UTP server config binary proto file to be passed into the launcher.
    val serverConfig: RegularFileProperty

    // A Java logging properties file to be loaded to run a UTP java process.
    val loggingProperties: RegularFileProperty
```
https://github.com/Flank/mirror-goog-studio-main/blob/ca80154e35b80e5c6757e6575a3e6157ca959c8a/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/utp/worker/RunUtpWorkParameters.kt

https://github.com/Flank/mirror-goog-studio-main/blob/mirror-goog-studio-main/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/testing/utp/UtpTestRunner.kt

```kotlin
/*
 * Runs Android Instrumentation tests using UTP (Unified Test Platform).
 */
class UtpTestRunner @JvmOverloads constructor(
        splitSelectExec: File?,
        processExecutor: ProcessExecutor,
        private val workerExecutor: WorkerExecutor,
        executor: ExecutorServiceAdapter,
        private val utpDependencies: UtpDependencies,
        private val versionedSdkLoader: SdkComponentsBuildService.VersionedSdkLoader,
        private val retentionConfig: RetentionConfig,
        private val useOrchestrator: Boolean,
        private val uninstallIncompatibleApks: Boolean,
        private val utpTestResultListener: UtpTestResultListener?,
        private val configFactory: UtpConfigFactory = UtpConfigFactory(),
        private val runUtpTestSuiteAndWaitFunc: (
            List<UtpRunnerConfig>, String, String, File, ILogger
        ) -> List<Boolean> = { runnerConfigs, projectName, variantName, resultsDir, logger ->
            runUtpTestSuiteAndWait(
                runnerConfigs, workerExecutor, projectName, variantName, resultsDir, logger,
                utpTestResultListener, utpDependencies)
        }
)
```

```kotlin
 TestRunner createTestRunner(
                WorkerExecutor workerExecutor,
                ExecutorServiceAdapter executorServiceAdapter,
                @Nullable UtpTestResultListener utpTestResultListener) {
            GradleProcessExecutor gradleProcessExecutor =
                    new GradleProcessExecutor(getExecOperations()::exec);

            if (getUnifiedTestPlatform().get()) {
                boolean useOrchestrator =
                        (getExecutionEnum().get() == ANDROID_TEST_ORCHESTRATOR
                                || getExecutionEnum().get() == ANDROIDX_TEST_ORCHESTRATOR);
                return new UtpTestRunner(
                        getBuildTools().splitSelectExecutable().getOrNull(),
                        gradleProcessExecutor,
                        workerExecutor,
                        executorServiceAdapter,
                        getUtpDependencies(),
                        getSdkBuildService()
                                .get()
                                .sdkLoader(
                                        getBuildTools().getCompileSdkVersion(),
                                        getBuildTools().getBuildToolsRevision()),
                        getRetentionConfig().get(),
                        useOrchestrator,
                        getUninstallIncompatibleApks().get(),
                        utpTestResultListener);
            } else {
                switch (getExecutionEnum().get()) {
                    case ANDROID_TEST_ORCHESTRATOR:
                    case ANDROIDX_TEST_ORCHESTRATOR:
                        Preconditions.checkArgument(
                                !getShardBetweenDevices().get(),
                                "Sharding is not supported with Android Test Orchestrator.");

                        return new OnDeviceOrchestratorTestRunner(
                                getBuildTools().splitSelectExecutable().getOrNull(),
                                gradleProcessExecutor,
                                getExecutionEnum().get(),
                                executorServiceAdapter);
                    case HOST:
                        if (getShardBetweenDevices().get()) {

                            return new ShardedTestRunner(
                                    getBuildTools().splitSelectExecutable().getOrNull(),
                                    gradleProcessExecutor,
                                    getNumShards().getOrNull(),
                                    executorServiceAdapter);
                        } else {

                            return new SimpleTestRunner(
                                    getBuildTools().splitSelectExecutable().getOrNull(),
                                    gradleProcessExecutor,
                                    executorServiceAdapter);
                        }
                    default:
                        throw new AssertionError("Unknown value " + getExecutionEnum().get());
                }
            }
        }
    }
```
https://github.com/Flank/mirror-goog-studio-main/blob/ca80154e35b80e5c6757e6575a3e6157ca959c8a/build-system/gradle-core/src/main/java/com/android/build/gradle/internal/tasks/DeviceProviderInstrumentTestTask.java

