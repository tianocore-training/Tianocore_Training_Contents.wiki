<!--- @file
  Catalog of Training.md for UEFI / EDK II Training Tianocore Contents wiki

  Copyright (c) 2021-2022, Intel Corporation. All rights reserved.<BR>

  Redistribution and use in source (original document form) and 'compiled'
  forms (converted to PDF, epub, HTML and other formats) with or without
  modification, are permitted provided that the following conditions are met:

  1) Redistributions of source code (original document form) must retain the
     above copyright notice, this list of conditions and the following
     disclaimer as the first lines of this file unmodified.

  2) Redistributions in compiled form (transformed to other DTDs, converted to
     PDF, epub, HTML and other formats) must reproduce the above copyright
     notice, this list of conditions and the following disclaimer in the
     documentation and/or other materials provided with the distribution.

  THIS DOCUMENTATION IS PROVIDED BY TIANOCORE PROJECT "AS IS" AND ANY EXPRESS OR
  IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
  MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO
  EVENT SHALL TIANOCORE PROJECT  BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
  SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
  PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS;
  OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
  WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR
  OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS DOCUMENTATION, EVEN IF
  ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

-->
# Catalog of UEFI / EDK II Training
Training material is now downloadable by its PDF from the following github : https://github.com/tianocore-training/Presentation_FW

The following table by Unit suggest the order with labs
- Unit 1: Overview of EDK II, UEFI Shell Lab, Platform Build Lab
- Unit 2: UEFI Aware OS -UEFI Secure boot, More details of the EDK II infrastructure and Labs with writing UEFI Applications, UEFI Driver Model with writing Lab
- Unit 3: Porting and Debugging using a Open Source example with EDK II
- Unit 4: Advanced topics for a shorter session after Units 1-3 completed: UEFI Network, UEFI Platform FW security, UEFI HII overview and lab

## Suggested Schedule with Labs 

| Unit 1     | Unit 2 | Unit 3 | Unit 4 |
| ---------- | ------ | ------ | ------ |
| **UEFI / FSP Boot Flow /USF** [**Overview**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_A_01_UEFI_Boot_Flow_Pres.pdf)   |  [**UEFI Aware OS -UEFI Secure boot**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_A_02_UEFI_Aware_OS_Pres.pdf)  |  [**EDK II Open Board Platform - MinPlatformPkg**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_D_05_EDK_II_Open_Source_MinPlatform_pres.pdf)  |  [**UEFI / EDK II Network -   Network Features ,  HTTP(s) Boot**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_01_UEFI_EDK_II_Network%20.pdf)  |
|  [**EDK II Build Environment & Process**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_B_01_EDK_II_Build_Processes_Pres.pdf) |   [**EDK II Libraries and Modules and Drivers**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_B_03_EDK_II_Modules_Libs_Drivers_Pres.pdf) | **Open Board Build - Lab** [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_05_Platform_Build_MinPlatform_Win_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_E_05_Platform_Build_MinPlatform_Linux_Lab.pdf) MinPlatformPkg – Up Xtreme | [**UEFI / EDK II Platform Firmware Security**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_03_UEFI_Platform_FW_Security_pres.pdf)   |
|  [**EDK II Build Spec Files**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_B_02_EDK_II_Build_Spec_Files_Pres.pdf) | [ **EDK II Platforms configuration Database (PCD)**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_B_04_Platform_Config_DB_PCD_Pres.pdf) |  **Continuous Integration (CI) Unit Test Framework for Developer Validation** [presentation](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_D_04_CI_Unit_Test_Framework_Validation.pdf)<br>**Labs:**<br> [Simics Lab](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_04_CI_Unit_Test_Framewrok_Validation_Simics_Lab.pdf) OR [non Simics Lab](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_04_CI_Unit_Test_Framewrok_Validation%20Lab.pdf) | [**UEFI Capsule Update**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_03_Capsule_Update_Pres.pdf)  |
|  [**Open Source UEFI Platforms**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_B_05_OpenSource_Platforms_Pres.pdf)  |   **How to Write UEFI Applications Lab** <br>Simics [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_04_Writing_UEFI_App_Simics_WIN_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_04_Writing_UEFI_App_Simics_Linux_Lab.pdf) <br>Non-Simics: [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_03_Writing_UEFI_App_WIN_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_03_Writing_UEFI_App_Linux_Lab.pdf)  |   **EDK II Debugging** [Presentation](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_D_02_EDK_II_Debugging_Pres.pdf)  <br>**Lab**<br>Simnics: [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_03_EDK_II_Debugging_Simics_Win_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_E_03_EDK_II_Debugging_Simics_Linux_Lab.pdf) <br>Non Simics: [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_03_EDK_II_Debugging_Win_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_E_03_EDK_II_Debugging_Linux_Lab.pdf) | [**Advanced Configuration and Power Interface (ACPI) Overview** ](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_08_ACPI_Overview_Pres.pdf) |
| **EDK II Platform Build Labs** <br>Simics Setup & Download <Br> [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_01_Build_Setup_Download_EDK_II_Win_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_01_Build_Setup_Download_EDK_II_Linux_Lab.pdf) <br> Build Simics QSP [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_02_Platform_Build_Win_QSP_Emulator_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_02_Platform_Build_Linux_Simics_Lab.pdf) <br>Non Simics <br>[Linux OVMF](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/Lab_Guides/_L_C_01_Platform_Build_OVMF-QEMU_Lab_guide.md) / [Win EmulatorPkg](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_01_Platform_Build_Win_Emulator_Lab.pdf) |  **UEFI Driver Model** [**Overview**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_D_01_UEFI_Driver_Pres.pdf) <br>**Labs:** <br> &nbsp;**UEFI Driver Wizard** -[Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_01_UEFI_Driver_Wizard_WIN_lab.pdf) <br>&nbsp;**Porting**<br>&nbsp;&nbsp;Simics: [Win]() / [Linux]()<br>&nbsp;&nbsp;Non-Simics: [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_E_02_UEFI_Driver_Port_WIN_Lab.pdf) - [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_E_02_UEFI_Driver_Port_Lab_Linux.pdf) | [**EDK II Debugging Through UEFI boot flow**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_D_03_EDK_II_Debugging_UEFI_Boot_Flow_pres.pdf)  | [**Source Level Debugging w/ Intel® System Debugger**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_06_EDK_II_Debug_with_Intel_System_Studio.pdf)  |
|**UEFI Shell** [**Overview**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_A_03_UEFI_Shell_App_Pres.pdf) <br>**Labs:**<br>&nbsp;Simics [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_03_UEFI_Shell_Simics_WIN_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_03_UEFI_Shell_Simics_Linux_Lab.pdf) <br>&nbsp;Non Simics:<br>[Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_C_02_UEFI_Shell_WIN_Lab.pdf) - [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_L_C_02_UEFI_Shell_Linux_Lab.pdf)  |   |   | **UEFI / EDK II - HII** [**Overview**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_04_0_UEFI_HII_Overview_Pres.pdf) - Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/Lab_Guides/_U4_04_1_UEFI_Driver_HII_Win_Lab_Guide.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/Lab_Guides/_L_U4_04_1_UEFI_Driver_HII_Lab_Guide.pdf) |
| | | | [**EDK II Open Board Porting**](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_07_EDK_II_Open_Source_Porting_pres.pdf) – MinPlatformPkg – KabyLake example |
| | | |
| | | | **Alternative Platform Build Labs:**|
|   |   |   |  EDK II Platform Build Lab, UP2  [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_05_Platform_Build_Lab_UP2_Win_gp.pdf) - [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_05_Platform_Build_Lab_UP2_Linux_gp.pdf) |
|   |   |   |  EDK II Platform Build Lab, MinnowBoard MAX [Win](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_05_Platform_Build_MAX_Win_Lab_gp.pdf) - [Linux](https://github.com/tianocore-training/Presentation_FW/blob/main/FW/Presentations/_U4_05_Platform_Build_MAX_Linux_Lab_gp.pdf) |

