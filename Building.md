Building alvr-org requires a computer with macOS 13 Ventura or later.

## Install Prerequisites
<details>
<summary>Click to show instructions</summary>

### 1. Make an Apple developer account
Create an Apple developer account for free at [developer.apple.com](https://developer.apple.com). A paid account is not required for running on your own headset.

### 2. Install Xcode and Xcode command line tools
Install Xcode or Xcode Beta from [developer.apple.com/xcode](https://developer.apple.com/xcode/).

After Xcode is installed, install the Xcode command line tools by opening Terminal.app and then running:
```
xcode-select --install
```

### 3. Install homebrew
In Terminal.app, install [homebrew](https://brew.sh/) using the instructions at [https://brew.sh](https://brew.sh/)

### 4. Install git
In Terminal.app, run:
```
brew install git
```

### 5. Uninstall homebrew versions of rustup/cargo
If you do not already have [homebrew](https://brew.sh/) installed, skip this step.
```
brew remove rust rustup-init
```

### 6. Install rustup
In Terminal.app, run the curl command from https://rustup.rs/
</details>

## Build visionOS client
<details>
<summary>Click to show instructions</summary>

### Clone the repository
In Terminal.app, run:
```
git clone --recursive https://github.com/alvr-org/alvr-visionos.git
cd alvr-visionos
```

### Build ALVR
In the same terminal, run `zsh build_and_repack.sh` to build the ALVR client library framework.

### Build visionOS client in Xcode
Open `ALVRClient.xcodeproj` in Finder, or open it directly with `Xcode.app` > `File` > `Open...`. Then, click on the **Project Navigator** icon:

<img width="265" alt="alvr-step1" src="https://github.com/alvr-org/alvr-visionos/assets/1224096/4bf17726-7c97-45d4-8b88-f6274898326b">

Next, click on the **ALVR Client* project, then click on **Signing and Capabilities**. Then, change the **Team** to your own signing keys.

<img width="1202" alt="alvr-step2" src="https://github.com/alvr-org/alvr-visionos/assets/1224096/832437f6-979f-4d08-8fbd-d395bb353bbc">

At the top of the window, click on the **current device**, then click on **Manage Run Destinations**.

<img width="341" alt="alvr-step3" src="https://github.com/alvr-org/alvr-visionos/assets/1224096/8e554161-1eec-4c77-8f71-02a9e0678ef5">

WIP WIP WIP, still writing this part

</details>