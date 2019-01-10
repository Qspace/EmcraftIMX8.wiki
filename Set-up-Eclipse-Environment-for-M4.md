# Install Eclipse CPP
# Install Eclipse ARM GNU Compiler
# Create project with BSP

Follow Working with Cortex-M4 on i.MX6 SoloX

Download BSP from NXP, choose Arm-GCC compiler

https://www.nxp.com/support/developer-resources/run-time-software/i.mx-developer-resources/i.mx-software-and-development-tool:IMX_SW

At the define symbol step, add symbol CPU_MIMX8MQ6DVAJZ instead ..SoloX

Source folder needed 

include_directories(${ProjDirPath}/../../../../../CMSIS/Include)

include_directories(${ProjDirPath}/../../../../../devices)

include_directories(${ProjDirPath}/../../..)

include_directories(${ProjDirPath}/..)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6/drivers)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6/utilities/io)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6/utilities/str)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6/utilities/log)

include_directories(${ProjDirPath}/../../../../../devices/MIMX8MQ6/utilities)

http://prntscr.com/lk6y7l


# Set up Debugger

Choose device at Run->Debug Configuration is MIMX8MQ6_M4

Patch JLink_debugger download from NXP

Choose JLink script file download from NXP

C:\Users\qsbk0\Downloads\EmcraftIMX8\NXP\iar_segger_support_patch_imx8\JLink_V633d\JLink_V633d\Devices\NXP\iMX8M

Choose RAM application at start up