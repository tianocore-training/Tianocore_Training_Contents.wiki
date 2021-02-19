<!--- @file
  Home.md for UEFI / EDK II Training Tianocore Contents wiki

  Copyright (c) 2020-2021, Intel Corporation. All rights reserved.<BR>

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
<img border="0" src="https://github.com/tianocore-training/Tianocore_Training_Contents/blob/master/assets/images/tianocoreTrainingLogo-black.jpg" width="100" height="100"/>

# Tianocore_Training_Contents

Links to all PDF slides: [Catalog of All Training](Catalog of Training)

Table of Contents and suggested course Schedule for the UEFI / EDK II Base Training

---

## **Schedule / outline**

The following is a link to each PDF for the corresponding presentation. 

|Title | Description | Module |
| ----------------- | ------------------------ | -------------- |
|  | **UEFI Modules** | |
|[UEFI Overview](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_00_TrainingMaterialContents.pdf) | Boot Flow, FSP, SMM | A |
|[UEFI Aware OS](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_A_02_UEFI_Aware_OS_Pres_gp.pdf) | Requirements, UEFI Secure Boot |A | 
|[UEFI Shell  ](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_A_03_UEFI_Shell_App_Pres_gp.pdf)  | UEFI Shell API, Scripts & CLI | A |
| | **EDK II Modules** | |
|[EDK II Overview](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_B_01_EDK_II_Build_Processes_Pres_gp.pdf)  | EDK II Infrastructure & Build Environment |  B|
|[EDK II Spec Files](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_B_02_EDK_II_Build_Spec_Files_Pres_gp.pdf)  |EDK II INF, DSC, DEC, FDF Specs  |  B|
|[EDK II Modules](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_B_03_EDK_II_Modules_Libs_Drivers_Pres_gp.pdf)  |  EDK II Module, Libraries, Apps and Drivers| B |
|[EDK II PCDs](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_B_04_Platform_Config_DB_PCD_Pres_gp.pdf)  |  Platform Config Database, PCDs| B |
|[Open Source Platforms](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_B_05_OpenSource_Platforms_Pres_gp.pdf)  |EDK II Open Source Platforms  |  B|
| | **Labs** | |
|EDK II Build Lab [Emulator Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_C_01_Platform_Build_Win_Emulator_Lab_gp.pdf)  / [ Ovmf Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_02_Platform_Build_Linux_Ovmf_Lab_gp.pdf) | Steps to build EDK II  | C |
|UEFI Shell Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_C_02_UEFI_Shell_WIN_Lab_gp.pdf)  / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_03_1_UEFI_Shell_Linux_Lab_gp.pdf) |  Shell Commands and Scripts| C |
|Writing UEFI Applications [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_C_03_Writing_UEFI_App_WIN_Lab_gp.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_10_Writing_UEFI_App_Linux_Lab_gp.pdf) | Steps to write UEFI Apps w/ EDK II    | C |
| | **UEFI & EDK II Modules** | |
|[UEFI Drivers](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_D_01_UEFI_Driver_Pres_gp.pdf)  |UEFI Driver Binding, Supported, Start, Stop  | D  |
|[EDK II Debugging](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_D_02_EDK_II_Debugging_Pres_gp.pdf)  | Tips and Tricks for Debugging with EDK II  | D |
|[Debugging UEFI Boot Flow](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_D_03_EDK_II_Debugging_UEFI_Boot_Flow_gp_pres.pdf)  | EDK II Source locations for Debugging  | D |
|  [Unit Test Framework](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_D_04_CI_Unit_Test_Framewrok_Validation.pdf)  | CI Unit Test Framework for Developer Validation | D |
|[EDK II MinPlatform](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_D_05_EDK_II_Open_Source_MinPlatform_pres_gp.pdf)  | EDK II Open Board Minimum Platform Infrastructure  | D  |
| | **Labs** | |
| UEFI Driver Wizard Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_E_01_UEFI_Driver_Wizard_WIN_lab_gp.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_12_0_UEFI_Driver_Wizard_lab_Linux_gp.pdf) | Create a UEFI Driver template | E |
| UEFI Driver Porting Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_E_02_UEFI_Driver_Port_WIN_Lab_gp.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_12_1_UEFI_Driver_Port_Lab_Linux_gp.pdf) | Port the Supported, Start & Stop | E |
| EDK II Debugging Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_E_03_EDK_II_Debugging_Win_Lab.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_L_16_EDK_II_Debugging_Linux_Pres_gp.pdf) | Change the default of DebugLib| E |
| [Unit Test Framework Lab](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_E_04_CI_Unit_Test_Framewrok_Validation%20Lab.pdf) | Steps to create a Unit Test | E |
| [Platform Build MinPlatform Lab](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_E_05_Platform_Build_MinPlatform_Win_Lab_gp.pdf) | Steps to Build Up Xtreme | E |
| | **UEFI & EDK II Advanced Modules** | |
| [UEFI Network](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_01_UEFI_EDK_II_Network%20.pdf) | UEFI w/ EDK II Network Overview| U |
| [UEFI Platform Security](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_02_UEFI_Platform_FW_Security_pres_gp-2.pdf) | UEFI Platform Security Overview | U |
| [Capsule Update](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_03_Capsule_Update_Pres_gp.pdf) | UEFI Capsule Update Overview | U |
| [UEFI HII Overview](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_04_0_UEFI_HII_Overview_Pres_gp.pdf) | UEFI Human Interface Infrastructure (HII)| U |
| UEFI HII Lab [Win](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_05_Platform_Build_Lab_UP2_Win_gp.pdf) / [Linux](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_04_1_UEFI_Driver_HII_Lab_Guide.pdf) | Steps to use VFR with HII| U |
| [EDK II Debug w/ Intel<sup>®</sup> System Studio](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_07_EDK_II_Debug_with_Intel_System_Studio.pdf) | Using Eclipse IDE for debugging EDK II | U |
| [Minplatform Porting](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_U4_07_EDK_II_Open_Source_Porting_pres_gp_2.pdf) | EDK II MinPlatform step-by-step guide for Porting Open Board Platforms| U|

<br>
<br>

### **PDF of presentations**

PDFs of all presentations can be downloaded from: https://github.com/tianocore-training/Presentation_FW  

For a zip of all PDFs:  <a href="https://github.com/tianocore-training/Presentation_FW/archive/master.zip">Download link </a>

The directory when extracted will be as follows:
- [Presentation_FW](https://github.com/tianocore-training/Presentation_FW)
    - **FW**
       - Presentations

---

## **Lab Training Material**
The following github repositories contain the Lab Material :  

- [Lab_Material_FW]( https://github.com/tianocore-training/Lab_Material_FW)
  - **FW**
    - Documentation - Help and report logs
    - DriverWizard - Python Script for UEFI driver template
    - edk2-ws
        - `setenv.sh` & `setenv.bat`
        - edk2-libc
    - LabSampleCode - Solutions for Lab exercises
<br>
<br>

- [PlatformBuild_MinPlatform_FW](https://github.com/tianocore-training/PlatformBuildLab_MinPlatform_FW)

  - **FW**
    - MinPlatformBuild
      - asl          - Asl Compiler          - Readme has download info
      - FTDI-Driver  - Serial / USB cable    - Readme has download info
      - UpX_Lab      - Lab Material and Lab Guide
      - TeraTerm	    - Terminal app          - Readme has download info
      - Nasm         - Nasm Assembler        - Readme has download info
  - Lab guide [Lab_Guide.md](https://github.com/tianocore-training/PlatformBuildLab_MinPlatform_FW/blob/master/FW/MinPlatformBuild/UpX_Lab/Lab_Guide.md)

When Presentations and Lab Material are downloaded the contents will be similar to the following: [Training Material Content PDF](https://github.com/tianocore-training/Presentation_FW/blob/master/FW/Presentations/_00_TrainingMaterialContents.pdf)

---
	  
## **On-line Self Paced web-based training:**
See full description at : https://github.com/tianocore/tianocore.github.io/wiki/UEFI-EDKII-Learning-Dev 

|Download | Launch Training |	Description|
| ----------------- | ------------------ |----------------- |
|[Zip file**](https://github.com/tianocore-training/Lesson-0/archive/master.zip) |[Launch](https://tianocore-training.github.io/Lesson-0/)    |Lesson 0: Defining Specifications' Role in Firmware |
|[Zip File**](https://github.com/tianocore-training/Lesson-1/archive/master.zip) |[Launch](https://tianocore-training.github.io/Lesson-1/)    |Lesson 1: Course Introduction and Pre-EFI (PEI) and Security (SEC) Phases |
|[Zip File**](https://github.com/tianocore-training/Lesson-2/archive/master.zip) | [Launch](https://tianocore-training.github.io/Lesson-2/)    |Lesson 2: Driver Execution Environment (DXE) |
|[Zip File**](https://github.com/tianocore-training/Lesson-3/archive/master.zip) | [Launch](https://tianocore-training.github.io/Lesson-3/)    |Lesson 3: UEFI Drivers |
|[Zip File**](https://github.com/tianocore-training/Lesson-4/archive/master.zip) | [Launch](https://tianocore-training.github.io/Lesson-4/)    |Lesson 4: Firmware and Data Storage|
|[Zip File**](https://github.com/tianocore-training/Lesson-5/archive/master.zip) | [Launch](https://tianocore-training.github.io/Lesson-5/)    |Lesson 5: Boot Device Selection (BDS) and Human Interface Infrastructure (HII)|

---

## For questions 
[email laurie0131](mailto:laurie.jarlstrom@intel.com)



Back to &nbsp;[ &larrhk; ](https://www.tianocore.org)<br>
[<img  border="0" src="https://github.com/tianocore/tianocore.github.io/blob/master/images/tianocore_logo_text_whitebkg.jpg" width="205" height="70"/>](http://www.tianocore.org)
