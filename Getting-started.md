# Test headline

Always check for updated instructions on [Zephyr getting started](https://docs.zephyrproject.org/latest/getting_started/getting_started.html) help page.
## Preparations
### Create project directory
`mkdir -p ~/Documents/Projects/Zephyr/walnut-esp`<br/>
`cd ~/Documents/Projects/Zephyr/walnut-esp`

## Setup Development Environment

Install [Homebrew](https://brew.sh).

Install the required tools:<br/>
<br/>
`brew install cmake ninja gperf ccache dfu-util qemu dtc python3`

## Get the code

### Clone Zephyr
`git clone https://github.com/zephyrproject-rtos/zephyr.git`

### Install python dependencies
`pip3 install -r zephyr/scripts/requirements.txt`

## Toolchain



### Clone mcuboot

### Clone the firmware
`git clone https://github.com/t21/walnut_zephyr.git`