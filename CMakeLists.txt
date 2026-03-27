#############################################################################################################################
# file:  CMakeLists.txt
# brief: Template "CMakeLists.txt" for building of executables and static libraries.
#
# usage: Edit "VARIABLES"-section to suit project requirements.
#        For debug build:
#          cmake -DCMAKE_TOOLCHAIN_FILE="$PWD\cubeide-gcc.cmake"  -S . -B Debug -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Debug
#          make -C Debug VERBOSE=1 -j
#        For release build:
#          cmake -DCMAKE_TOOLCHAIN_FILE="$PWD\cubeide-gcc.cmake"  -S . -B Release -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release
#          make -C Release VERBOSE=1 -j
#############################################################################################################################
cmake_minimum_required(VERSION 3.20)

###################### CONSTANTS ######################################
set (PROJECT_TYPE_EXECUTABLE          "exe")
set (PROJECT_TYPE_STATIC_LIBRARY      "static-lib")
set (MCPU_CORTEX_M0				      "-mcpu=cortex-m0")
set (MCPU_CORTEX_M0PLUS				  "-mcpu=cortex-m0plus")
set (MCPU_CORTEX_M3				      "-mcpu=cortex-m3")
set (MCPU_CORTEX_M4				      "-mcpu=cortex-m4")
set (MCPU_CORTEX_M7				      "-mcpu=cortex-m7")
set (MCPU_CORTEX_M33				  "-mcpu=cortex-m33")
set (MCPU_CORTEX_M55				  "-mcpu=cortex-m55")
set (MCPU_CORTEX_M85				  "-mcpu=cortex-m85")
set (MFPU_FPV4_SP_D16                 "-mfpu=fpv4-sp-d16")
set (MFPU_FPV4                        "-mfpu=vfpv4")
set (MFPU_FPV5_D16                    "-mfpu=fpv5-d16")
set (RUNTIME_LIBRARY_REDUCED_C        "--specs=nano.specs")
set (RUNTIME_LIBRARY_STD_C            "")
set (RUNTIME_LIBRARY_SYSCALLS_MINIMAL "--specs=nosys.specs")
set (RUNTIME_LIBRARY_SYSCALLS_NONE    "")
set (MFLOAT_ABI_SOFTWARE              "-mfloat-abi=soft")
set (MFLOAT_ABI_HARDWARE              "-mfloat-abi=hard")
set (MFLOAT_ABI_MIX                   "-mfloat-abi=softfp")
#######################################################################

###################### VARIABLES ######################################
set (PROJECT_NAME             			"1_Task_Creation")
set (PROJECT_TYPE             			"exe")
set (LINKER_SCRIPT            			"../STM32F767ZITX_FLASH.ld")
set (MCPU                     			"-mcpu=Cortex-M7")
set (MFPU                 				"-mfpu=fpv5-d16")
set (MFLOAT_ABI               			"")
set (RUNTIME_LIBRARY          			"--specs=nano.specs")
set (RUNTIME_LIBRARY_SYSCALLS 			"--specs=nosys.specs")
set (JLinkExe							"C:/Program Files/SEGGER/JLink/JLink.exe")
set (JLink_Debug_FLAGS					"-CommandFile \"${CMAKE_HOME_DIRECTORY}/tools/utils/Flash/flashDebug.jlink\"")
set (JLink_Release_FLAGS				"-CommandFile \"${CMAKE_HOME_DIRECTORY}/tools/utils/Flash/flashRelease.jlink\"")

set (PROJECT_SOURCES
	# LIST SOURCE FILES HERE
	Startup/startup_stm32f767zitx.s
	Sources/main.c
	Sources/syscalls.c
	Sources/sysmem.c
	Sources/system_stm32f7xx.c
	# FreeRTOS c files
	# FreeRTOS/*.c
	Drivers/FreeRTOS/Source/croutine.c
	Drivers/FreeRTOS/Source/event_groups.c
	Drivers/FreeRTOS/Source/list.c
	Drivers/FreeRTOS/Source/queue.c
	Drivers/FreeRTOS/Source/stream_buffer.c
	Drivers/FreeRTOS/Source/tasks.c
	Drivers/FreeRTOS/Source/timers.c
	# FreeRTOS/portable/GCC/ARM_CM7/r0p1/*.c 
	Drivers/FreeRTOS/Source/portable/GCC/ARM_CM7/r0p1/port.c
	# FreeRTOS/Source/portable/MemMang
	Drivers/FreeRTOS/Source/portable/MemMang/heap_4.c
	# Segger RTT files
	Drivers/SeggerRTT/src/SEGGER_RTT.c
	Drivers/SeggerRTT/src/SEGGER_RTT_printf.c
	# HAL Driver Source files
	Drivers/HAL_Driver/Src/stm32f7xx_hal_adc_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_adc.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_can.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_cec.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_cortex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_crc_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_crc.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_cryp_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_cryp.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dac_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dac.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dcmi_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dcmi.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dfsdm.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dma_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dma.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dma2d.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_dsi.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_eth.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_exti.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_flash_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_flash.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_gpio.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_hash_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_hash.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_hcd.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_i2c_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_i2c.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_i2s.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_irda.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_iwdg.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_jpeg.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_lptim.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_ltdc_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_ltdc.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_mdios.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_mmc.c
	# Drivers/HAL_Driver/Src/stm32f7xx_hal_msp_template.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_nand.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_nor.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_pcd_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_pcd.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_pwr_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_pwr.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_qspi.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_rcc_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_rcc.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_rng.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_rtc_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_rtc.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_sai_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_sai.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_sd.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_sdram.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_smartcard_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_smartcard.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_smbus.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_spdifrx.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_spi_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_spi.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_sram.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_tim_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_tim.c
	# Drivers/HAL_Driver/Src/stm32f7xx_hal_timebase_rtc_alarm_template.c
	# Drivers/HAL_Driver/Src/stm32f7xx_hal_timebase_rtc_wakeup_template.c
	# Drivers/HAL_Driver/Src/stm32f7xx_hal_timebase_tim_template.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_uart_ex.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_uart.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_usart.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal_wwdg.c
	Drivers/HAL_Driver/Src/stm32f7xx_hal.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_adc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_crc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_dac.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_dma.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_dma2d.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_exti.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_fmc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_gpio.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_i2c.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_lptim.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_pwr.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_rcc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_rng.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_rtc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_sdmmc.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_spi.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_tim.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_usart.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_usb.c
	Drivers/HAL_Driver/Src/stm32f7xx_ll_utils.c
	)

set (PROJECT_DEFINES
	# LIST COMPILER DEFINITIONS HERE
	STM32F767xx
	__SOFT_FP__
    )

set (PROJECT_INCLUDES
	# LIST INCLUDE DIRECTORIES HERE
	Drivers/CMSIS/Device/ST/STM32F7xx/Include/
	Drivers/CMSIS/Include/
	Drivers/FreeRTOS/Source/include/
	Drivers/FreeRTOS/Source/portable/GCC/ARM_CM7/r0p1/
	Drivers/SeggerRTT/inc/
	Drivers/FreeRTOS/Source/CMSIS_RTOS/
	Drivers/HAL_Driver/Inc/
    )

############ MODIFY ACCORDING TO REQUIREMENTS) ########################

#######################################################################

################## PROJECT SETUP ######################################
project(${PROJECT_NAME})
enable_language(ASM)

if (${PROJECT_TYPE} MATCHES ${PROJECT_TYPE_EXECUTABLE})
  add_executable(${PROJECT_NAME} ${PROJECT_SOURCES})
  add_custom_command(TARGET ${CMAKE_PROJECT_NAME} POST_BUILD COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${CMAKE_PROJECT_NAME}>)
elseif (${PROJECT_TYPE} MATCHES ${PROJECT_TYPE_STATIC_LIBRARY})
  add_library(${PROJECT_NAME} ${PROJECT_SOURCES})
endif()

add_custom_target(flashDebug
	COMMAND ${JLinkExe} ${JLink_Debug_FLAGS}
	COMMENT "Running flash for the debug build..."
)

add_custom_target(flashRelease
	COMMAND ${JLinkExe} ${JLink_Release_FLAGS}
	COMMENT "Running flash for the release build..."
)

add_compile_definitions (${PROJECT_DEFINES})
include_directories (${PROJECT_INCLUDES})

set (CMAKE_EXECUTABLE_SUFFIX ".elf")
set (CMAKE_STATIC_LIBRARY_SUFFIX ".a")
set (CMAKE_C_FLAGS "${MCPU} -std=gnu11 ${MFPU_FPV5_D16} ${MFLOAT_ABI_HARDWARE} ${RUNTIME_LIBRARY} -mthumb -Wall -Werror")
set (CMAKE_EXE_LINKER_FLAGS "-T${LINKER_SCRIPT} ${RUNTIME_LIBRARY_SYSCALLS} -Wl,-Map=test.map -Wl,--gc-sections -static -Wl,--start-group -lc -lm -Wl,--end-group")
set (CMAKE_ASM_FLAGS "${CMAKE_C_FLAGS} -x assembler-with-cpp")
