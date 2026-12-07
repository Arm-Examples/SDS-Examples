# DataTest application

The **[DataTest](DataTest.cproject.yml)** application is used to verify SDSIO communication by recording and playing back data on the **B-U585I-IOT02A** board and playing back data on the **SSE-300 AVH-FVP simulator**.

Before running DataTest, complete the [pre-requisites and tool setup](../README.md#pre-requisite) and review the [board setup](../README.md#st-b-u585i-iot02a-board) in the main [README](../README.md). Shared [build target information](../README.md#build-targets) is also documented there.

## DataTest Project on the ST B-U585I-IOT02A board

The **DataTest** project allows you to verify the SDSIO communication and it is recommended to use this project first.

Build and run this project in VS Code by following these steps:

1. Connect a **USB cable** between the host **PC** and the **STLK (CN8)** connector on the board.
2. In the **Arm SDS** extension:
     - click **...**, select **Open Configuration in Workspace...**, and select **datatest.sdsio.yml**.
     - click **Connect SDSIO Monitor** to start the [SDSIO-Server](https://arm-software.github.io/SDS-Framework/main/utilities.html#sdsio-server) with the configuration specified in the **datatest.sdsio.yml** file.
3. In the **Arm CMSIS Solution** extension:
     - click **Manage Solution Settings** and configure:
       - for **Target type** select **B-U585I-IOT02A**.
       - for **Project** select **DataTest**.
     - click **Build Solution** to create an executable image.
     - click **Load and Debug Application** to download the application to the board and start a debug session, then select **Continue (F5)** to run the application.
4. Open the VS Code **Serial Monitor** and start monitoring the application output (STDIO) on the STLink Virtual COM port, observe the application output (STDIO) in the **Serial Monitor** like below:

```txt
99% idle
99% idle
```

> **Notes:**
>
> - It is possible to configure the input data bandwidth by editing `ALGO_TEST_BANDWIDTH` define in the [algorithm_config.h](algorithm_config.h) file.
>   Default bandwidth is configured to `100000U` which means approximately 100000 bytes per second.
> - The selected **datatest.sdsio.yml** configuration sets `datatest/SDS Recordings` as the working directory for SDS playback.
>   For details on the **sdsio.yml** configuration format and available options, refer to
>   the [documentation](https://arm-software.github.io/SDS-Framework/main/yaml.html#sdsio-configuration-file-sdsioyml).

### Recording

To perform a recording, follow these steps:

- To start recording, use one of the following methods:
  - click the `Start Recording` button in the `Arm SDS` extension.
  - press the `R` key in the VS Code Terminal running the SDSIO-Server.
  - press the **User** button on the board.
- To stop recording, use one of the following methods:
  - click the `Stop IO (Playback/Recording)` button in the `Arm SDS` extension.
  - press the `S` key in the VS Code Terminal running the SDSIO-Server.
  - press the **User** button on the board again.

**Output of SDSIO-Server during recording**

```txt
SDSIO-Server 3.x.y
Press 'Ctrl+C' or 'X' to exit
Working directory: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\datatest\SDS Recordings
SDS configuration: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\datatest.sdsio.yml
Starting monitor server on port 6060
SDSIO command input: R=Record, P=playback, S/s=stop, T/t=reset, Q/q=query flags, X/x=exit, A-H=set flags 0-7, a-h=clear flags 0-7
SDSIO-Server connecting to socket host 127.0.0.1:5100...
Monitor client connected
SDSIO-Client connected
sdsFlags = 0x10000000
99% idle
99% idle
Monitor command received: SDSIO_MON_FLAGS (set=0x80000000, clear=0x20000000, play_step=0)
sdsFlags = 0x90000000
Record:    Test_In (Test_In.0.sds)
Record:    Test_Out (Test_Out.0.sds)
98% idle
99% idle
Monitor command received: SDSIO_MON_FLAGS (set=0x00000000, clear=0xA0000000, play_step=0)
sdsFlags = 0x10000000
Closed:    Test_In (Test_In.0.sds)
Closed:    Test_Out (Test_Out.0.sds)
```

**Application output in the Serial Monitor**

```txt
99% idle
==== SDS recording started
98% idle
99% idle
99% idle
==== SDS recording stopped
99% idle
```

Each run records two files: `Test_In.<n>.sds` and `Test_Out.<n>.sds` in the folder where SDSIO-Server was started. `<n>` is a sequential number.

**Check SDS Files**

The [SDS-Check](https://arm-software.github.io/SDS-Framework/main/utilities.html#sds-check) utility verifies SDS files for consistency. For example:

```bash
>sds-check -i Test_In.0.sds
File Name         : Test_In.0.sds
File Size         : 370.476 bytes
Number of Records : 369
Recording Time    : 3.679 ms
Recording Interval: 10 ms
Data Size         : 367.524 bytes
Block Size        : 996 bytes
Data Rate         : 99.600 byte/s
Max Jitter        : 1 ms, in record 1
Validation passed
```

### Playback

To perform a playback, follow these steps:
- To start playback, use one of the following methods:
  - click the `Start Playback` button in the `Arm SDS` extension.
  - press the `P` key in the VS Code Terminal running the SDSIO-Server.
- The playback will stop automatically when it plays all the data from the SDS file.

The stream `Test_In.<n>.sds` is read back and the algorithm processes this data.
The stream `Test_Out.<n>.p.sds` is written containing results of the test algorithm.
The SDS file `Test_Out.<n>.p.sds` created during playback should be identical to the `Test_Out.<n>.sds` file created during the recording.

**Output of SDSIO-Server during playback**

```txt
SDSIO-Server 3.x.y
Press 'Ctrl+C' or 'X' to exit
Working directory: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\datatest\SDS Recordings
SDS configuration: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\datatest.sdsio.yml
Starting monitor server on port 6060
SDSIO command input: R=Record, P=playback, S/s=stop, T/t=reset, Q/q=query flags, X/x=exit, A-H=set flags 0-7, a-h=clear flags 0-7
SDSIO-Server connecting to socket host 127.0.0.1:5100...
Monitor client connected
SDSIO-Client connected
sdsFlags = 0x10000000
99% idle
Monitor command received: SDSIO_MON_FLAGS (set=0xA0000000, clear=0x00000000, play_step=0)
sdsFlags = 0xB0000000
Playback step 0: Play Test_In.0.sds
Playback:  Test_In (Test_In.0.sds)
Record:    Test_Out (Test_Out.0.p.sds)
98% idle
99% idle
Closed:    Test_In (Test_In.0.sds)
Closed:    Test_Out (Test_Out.0.p.sds)
sdsFlags = 0x30000000
```

**Application output in the Serial Monitor**

```txt
99% idle
==== SDS playback started
98% idle
99% idle
99% idle
99% idle
99% idle
99% idle
==== SDS playback stopped
99% idle
```

## DataTest Project on the AVH-FVP Simulator (playback only)

The **DataTest** can be also executed on [AVH-FVP](https://github.com/ARM-software/AVH) simulation models by following these steps:

1. Rename **algorithm.sdsio.yml** to, for example **algorithm.sdsio.yml_**, so simulation script uses **datatest.sdsio.yml**.
   After the simulation, rename **algorithm.sdsio.yml_** back to **algorithm.sdsio.yml** so the **AlgorithmTest** example can use it.
2. In the **Arm CMSIS Solution** extension:
     - click **Manage Solution Settings** and configure:
       - for **Target type** select **SSE-300**.
       - for **Project** select **DataTest**.
     - click **Build Solution** to create an executable image.
     - click **Load and Run Application** to run the application on the simulator.

**FVP simulation output in the terminal**

```txt
Executing task: FVP_Corstone_SSE-300 -f Board/Corstone-300/fvp_config.txt -a out/DataTest/SSE-300/Debug/DataTest.hex 

SDSIO VSI interface initialized successfully
==== SDS playback started
==== SDS playback stopped

Info: /OSCI/SystemC: Simulation stopped by user.
```

> **Notes:**
>
> - The simulator target only supports playback mode.
> - The selected **datatest.sdsio.yml** configuration sets `datatest/SDS Recordings` as the working directory for SDS playback.
>   For details on the **sdsio.yml** configuration format and available options, refer to
>   the [documentation](https://arm-software.github.io/SDS-Framework/main/yaml.html#sdsio-configuration-file-sdsioyml).
> - The VSI script used by the simulator also writes a debug log named `sdsio.log` to the working directory.
