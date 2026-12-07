# SDS Application for ST B-U585I-IOT02A board with SDSIO using RTT Interface

This application is an example of using [**Edge Impulse Keyword Spotting ML algorithm**](https://studio.edgeimpulse.com/public/547356/live) on a physical board.
It lets you record and play back real-world data streams on physical hardware, feeding
them to your algorithm for testing. The data streams are stored in SDS data files.

> Note: This keyword spotting detects keyword **Hello World**.

## Pre-Requisite

To run this example:

- Install [Keil Studio for VS Code](https://marketplace.visualstudio.com/items?itemName=Arm.keil-studio-pack) and run a Blinky example on the board to verify tool installation.
- Install [Arm SDS for VS Code](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-sds) extension.
- Use `cpackget add ARM::SDS` to add the SDS Framework.

Optional, for users who don’t use **Arm SDS for VS Code**:
- Setup the [SDS Python utilities](https://arm-software.github.io/SDS-Framework/main/utilities.html#sdsio-server).
- Setup the [Python environment](https://arm-software.github.io/SDS-Framework/main/utilities.html#setup) for running the SDS Utilities.

## ST B-U585I-IOT02A board

The [ST B-U585I-IOT02A](https://www.keil.arm.com/boards/stmicroelectronics-b-u585i-iot02a-revc-c3bc599/) board is based on a Cortex-M33 processor. For using the integrated ST-Link install the [ST-Link USB driver](https://www.st.com/en/development-tools/stsw-link009.html) or your computer and update the firmware.

## Projects

The `SDS.csolution.yml` application is configured for the targets [B-U585I-IOT02A](https://www.keil.arm.com/boards/stmicroelectronics-b-u585i-iot02a-revc-c3bc599/guide/) or [SSE-300](https://github.com/ARM-software/AVH) FVP simulation models.

It contains two projects:

- **[AlgorithmTest](./algorithm/AlgorithmTest.cproject.yml)**: Verifies a Keyword Spotting ML algorithm with recording and playback of SDS data files on hardware and simulator.
- **[DataTest](./datatest/DataTest.cproject.yml)**: Verifies the SDSIO interface on hardware and simulator.

> Note: Documentation on using **DataTest** project can be found in a separate [README.md](./datatest/README.md)

## Layer Type: Board and Layer Type: SDSIO

The board layer implements the Hardware Abstraction Layer (HAL) layer. Depending on the selected target, a different board implementation with the appropriate I/O interface is used:

- [Board.clayer.yml](./Board/B-U585I-IOT02A/Board.clayer.yml) and [sdsio_rtt.clayer.yml](./sdsio/rtt/sdsio_rtt.clayer.yml) configure the **SEGGER RTT interface over the ST-Link debug connection** for SDSIO communication.
- [Board.clayer.yml](./Board/Corstone-300/Board.clayer.yml) and [sdsio_fvp.clayer.yml](./sdsio/fvp/sdsio_fvp.clayer.yml) configure the **VSI Interface** to the AVH FVP simulator for SDSIO communication.

## Layer Type: Edge Impulse layer

This layer contains the ML model that is used in the **AlgorithmTest**.

#### ML Model update procedure

1. **Clone the project**  
   Clone the [**Tutorial: Responding to your voice**](https://studio.edgeimpulse.com/public/547356/live)
   project from Edge Impulse.
2. **Build CMSIS pack**  
   - Under **Time series data, Spectral Analysis, Classification, Anomaly Detection (K-means)**, select **Deployment**.
   - Under **Search deployment options**, type `Open`, then choose **Open CMSIS pack (Generates a CMSIS Software Component pack)**.
   - Click **Build** to generate the CMSIS pack.
3. **Download and extract**  
   Once the build completes, download the generated ZIP file: `tutorial_-responding-to-your-voice-cmsis-package-v<version>.zip`
   Extract its contents locally.
4. **Copy updated packs**  
   Copy the contents of the extracted `.pack` files into: `./algorithm/ML/Packs/EdgeImpulse`.
   Maintain the same directory structure and organization as the existing packs.
5. **Update layer configuration**  
   Edit the [**edgeimpulse.clayer.yml**](./algorithm/ML/EI/Layer/edgeimpulse.clayer.yml) file and update all version references to match the new pack versions.

## Build Targets

- **`Debug`**: Debug version of the application used for recording/playback of input data and algorithm output data.
- **`Release`**: Release version of the application used for recording/playback of input data and algorithm output data.

> Note: Only difference between `Debug` and `Release` targets is compiler optimization level and the amount of debug information printed to the STDIO.

For more details, refer to the [SDS Template Application](https://arm-software.github.io/SDS-Framework/main/template.html).

## AlgorithmTest Project on the ST B-U585I-IOT02A board

The **AlgorithmTest** project includes an **Edge Impulse Keyword Spotting ML model** that you can verify using the SDS-Framework.

#### Key Components

**Audio Capture** ([data_in_user.c](algorithm/data_in_user.c)):

- Initializes the on-board microphone using the CMSIS vStream driver.
- Captures audio samples and prepares them for ML inference by removing DC offset in the captured samples.
- Provides the processed audio data for SDS recording.

**Algorithm Processing** ([algorithm_user.cpp](algorithm/algorithm_user.cpp)):

- Initializes the ML model.
- Performs the ML inference pipeline, including pre-processing, inference, and post-processing.
- Copies detection results to the output buffer for SDS recording.
- Outputs `helloworld` classification results to the STDIO when the detection confidence exceeds 60%.

#### Hardware setup and running the example

Build and run this project in VS Code by following these steps:

1. Connect a **USB cable** between the host **PC** and the **STLK (CN8)** connector on the board.
2. In the **Arm SDS** extension:
     - click **...**, select **Open Configuration in Workspace...**, and select **algorithm.sdsio.yml**.
     - click **Connect SDSIO Monitor** to start the [SDSIO-Server](https://arm-software.github.io/SDS-Framework/main/utilities.html#sdsio-server) with the configuration specified in the **algorithm.sdsio.yml** file.
3. In the **Arm CMSIS Solution** extension:
     - click **Manage Solution Settings** and configure:
       - for **Target type** select **B-U585I-IOT02A**.
       - for **Project** select **AlgorithmTest**.
     - click **Build Solution** to create an executable image.
     - click **Load and Debug Application** to download the application to the board and start a debug session, then select **Continue (F5)** to run the application.
4. Open the VS Code **Serial Monitor** and start monitoring the application output (STDIO) on the STLink Virtual COM port, observe the application output (STDIO) in the **Serial Monitor** like below:

```txt
88% idle
88% idle
```

> **Note:**
>
> - The selected **algorithm.sdsio.yml** configuration sets `algorithm/SDS Recordings` as the working directory for SDS recording and playback.
>   For details on the **sdsio.yml** configuration format and available options, refer to
>   the [documentation](https://arm-software.github.io/SDS-Framework/main/yaml.html#sdsio-configuration-file-sdsioyml).

### Recording

To perform a recording, follow these steps:

- To start recording, use one of the following methods:
  - click the `Start Recording` button in the `Arm SDS` extension.
  - press the `R` key in the VS Code Terminal running the SDSIO-Server.
  - press the **User** button on the board.
- Say the `Hello World` keyword a few times.
- To stop recording, use one of the following methods:
  - click the `Stop IO (Playback/Recording)` button in the `Arm SDS` extension.
  - press the `S` key in the VS Code Terminal running the SDSIO-Server.
  - press the **User** button on the board again.

**Output of SDSIO-Server during recording**

```txt
SDSIO-Server 3.x.y
Press 'Ctrl+C' or 'X' to exit
Working directory: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\algorithm\SDS Recordings
SDS configuration: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\algorithm.sdsio.yml
Starting monitor server on port 6060
SDSIO command input: R=Record, P=playback, S/s=stop, T/t=reset, Q/q=query flags, X/x=exit, A-H=set flags 0-7, a-h=clear flags 0-7
SDSIO-Server connecting to socket host 127.0.0.1:5100...
Monitor client connected
SDSIO-Client connected
sdsFlags = 0x10000000
88% idle
85% idle
Monitor command received: SDSIO_MON_FLAGS (set=0x80000000, clear=0x20000000, play_step=0)
sdsFlags = 0x90000000
Record:   ML_In (ML_In.0.sds)
Record:   ML_Out (ML_Out.0.sds)
89% idle
90% idle
85% idle
83% idle
88% idle
85% idle
86% idle
88% idle
Monitor command received: SDSIO_MON_FLAGS (set=0x00000000, clear=0xA0000000, play_step=0)
sdsFlags = 0x10000000
Closed:   ML_In (ML_In.0.sds)
Closed:   ML_Out (ML_Out.0.sds)
87% idle
```

**Application output in the Serial Monitor**

```txt
88% idle
==== SDS recording started
87% idle
86% idle
Timing: DSP 19 ms, inference 10 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.917969
  noise: 0.000000
  unknown: 0.082031
 :
Timing: DSP 19 ms, inference 10 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.996094
  noise: 0.000000
  unknown: 0.000000
==== SDS recording stopped
87% idle
```

Each run records two files: `ML_In.<n>.sds` and `ML_Out.<n>.sds` in the folder where SDSIO-Server was started. `<n>` is a sequential number.

**Check SDS Files**

The [SDS-Check](https://arm-software.github.io/SDS-Framework/main/utilities.html#sds-check) utility verifies SDS files for consistency. For example:

```bash
>sds-check -i ML_In.0.sds
File Name         : ML_In.0.sds
File Size         : 286.824 bytes
Number of Records : 37
Recording Time    : 9 s
Recording Interval: 239 ms
Data Size         : 286.528 bytes
Block Size        : 7.744 bytes
Data Rate         : 32.402 byte/s
Max Jitter        : 1 ms, in record 16
Validation passed
```

### Playback

To perform a playback, follow these steps:
- To start playback, use one of the following methods:
  - click the `Start Playback` button in the `Arm SDS` extension.
  - press the `P` key in the VS Code Terminal running the SDSIO-Server.
- The playback will stop automatically when it plays all the data from the SDS file.

The stream `ML_In.<n>.sds` is read back and the algorithm processes this data.
The stream `ML_Out.<n>.p.sds` is written containing results of the test algorithm.
The SDS file `ML_Out.<n>.p.sds` created during playback should be identical to the `ML_Out.<n>.sds` file created during the recording.

**Output of SDSIO-Server during playback**

```txt
SDSIO-Server 3.x.y
Press 'Ctrl+C' or 'X' to exit
Working directory: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\algorithm\SDS Recordings
SDS configuration: ...\Arm-Examples\SDS-Examples\ST\B-U585I-IOT02A\KeywordSpotting_RTT\algorithm.sdsio.yml
Starting monitor server on port 6060
SDSIO command input: R=Record, P=playback, S/s=stop, T/t=reset, Q/q=query flags, X/x=exit, A-H=set flags 0-7, a-h=clear flags 0-7
SDSIO-Server connecting to socket host 127.0.0.1:5100...
Monitor client connected
SDSIO-Client connected
sdsFlags = 0x10000000
88% idle
85% idle
Monitor command received: SDSIO_MON_FLAGS (set=0xA0000000, clear=0x00000000, play_step=0)
sdsFlags = 0xB0000000
Playback step 0: Play ML_In.0.sds
Playback:  ML_In (ML_In.0.sds)
Record:    ML_Out (ML_Out.0.p.sds)
91% idle
40% idle
Closed:    ML_In (ML_In.0.sds)
Closed:    ML_Out (ML_Out.0.p.sds)
sdsFlags = 0x30000000
50% idle
99% idle
```

**Application output in the Serial Monitor**

```txt
88% idle
85% idle
==== SDS playback started
91% idle
Timing: DSP 19 ms, inference 10 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.917969
  noise: 0.000000
  unknown: 0.082031
 :
Timing: DSP 19 ms, inference 10 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.996094
  noise: 0.000000
  unknown: 0.000000
==== SDS playback stopped
50% idle
99% idle
```

> **Note:**
>
> - The playback implementation replays recordings as quickly as possible and does not account for timeslot data.
>   During playback, the ML system receives the same recorded input data, so timing information is not relevant in this context.

## AlgorithmTest Project on the AVH-FVP Simulator (playback only)

The **AlgorithmTest** can be also executed on [AVH-FVP](https://github.com/ARM-software/AVH) simulation models by following these steps:

1. Verify that **algorithm.sdsio.yml** exists in the current directory.
2. In the **Arm CMSIS Solution** extension:
     - click **Manage Solution Settings** and configure:
       - for **Target type** select **SSE-300**.
       - for **Project** select **AlgorithmTest**.
     - click **Build Solution** to create an executable image.
     - click **Load and Run Application** to run the application on the simulator.

**FVP simulation output in the terminal**

```txt
Executing task: FVP_Corstone_SSE-300 -f Board/Corstone-300/fvp_config.txt -a out/AlgorithmTest/SSE-300/Debug/AlgorithmTest.hex 

SDSIO VSI interface initialized successfully
==== SDS playback started
Timing: DSP 53 ms, inference 13 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.917969
  noise: 0.000000
  unknown: 0.082031
 :
Timing: DSP 53 ms, inference 13 ms, anomaly 0 ms
Classification predictions:
  helloworld: 0.996094
  noise: 0.000000
  unknown: 0.000000
0% idle
==== SDS playback stopped

Info: /OSCI/SystemC: Simulation stopped by user.
```

> **Notes:**
>
> - The simulator target only supports playback mode.
> - The selected **algorithm.sdsio.yml** configuration sets `algorithm/SDS Recordings` as the working directory for SDS playback.
>   For details on the **sdsio.yml** configuration format and available options, refer to
>   the [documentation](https://arm-software.github.io/SDS-Framework/main/yaml.html#sdsio-configuration-file-sdsioyml).
> - The VSI script used by the simulator also writes a debug log named `sdsio.log` to the working directory.
