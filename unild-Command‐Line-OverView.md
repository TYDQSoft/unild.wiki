unild(universal linker editor) version 0.0.4    
Commands:unild [parameters] (Linking commands and command values are not case-sensitive,while the value,file name and path not)    
Tips 1:Implicit section will not be auto-generated in the file,cannot be linked in specified section.    
Tips 2:Default is output an ELF Format File,but the ELF Format File Type should be specifiedbefore the linking stage start.    
Tips 3:Sign $ and Sign 0x/0X are specified that the value is hexdecimal value.    
Available Commands:    
--verbose,--cui,--console    
  Enable the linking hint of the unild.    
--untypedbinary,--binary,--untyped,--notype    
  Set the output format type to untyped binary(pure binary).    
--version,--linker-version,--linkerversion    
  Show the version of the unild.    
--smartlinking,--smart,--smartlink,--smart-linking,--smart-link    
  Enable the smart linking of the unild(disable the linking all option).    
--linkallsection,--linkallsect,--nosmartlinking,--linkall,--nosmart,--nosmartlinking--no-smartlink,--no-smartlinking,--no-smart-linking    
  Disable the smart linking of the unild(enable the linking all option).    
--no-symbol,--discard-symbol,--strip-symbol,--delete-symbol    
  Erase the static symbol of the output file(disable the keeping symbol option).    
--symbolic,--keep-symbol,--maintain-symbol    
  Maintain the static symbol of the output file(disable the deleting symbol option).    
--no-executable-stack,--no-executablestack,--no-exec-stack,--no-execstack    
  Check the executable stack(ELF Files Only)    
--readonlygot,--readonly-got    
  Disable the Writable Got(Global Offset Table) section(ELF Files Only).    
--writablegot,--writable-got    
  Enable the Writable Got(Global Offset Table) section(ELF Files Only,Default).    
--uncheckedgot,--unchecked-got    
  Enable the Unchecked Got(Global Offset Table) section(ELF Files Only,Default).    
--interpreter,--interp    
  Specify the path of the interpreter(ELF PIE only,Default is no interpreter).    
--output-file-name,--output-filename,--outputfilename,--output    
  Specify output file name(Cannot lack,otherwise a error will thrown).    
--input-file,--inputfile,--input    
  Specify the input file name(can be multiple).    
--input-file-path,--input-filepath,--inputfilepath,--input-path,--inputpath    
  Specify the path contains input file(without subdirectory).    
--input-file-path-with-subdir,--input-filepath-with-subdir,--inputfilepath-with-subdir,--input-file-path-withsubdir,--input-filepath-withsubdir,--inputfilepath-withsubdir,--input-path-with-subdir,--input-path-withsubdir,--inputpath-withsubdir,--inputpathw    
  Specify the path contains input file(with subdirectory).    
--dynamic-library,--dynamiclibrary,--shared-library,--sharedlibrary    
  Specify the dynamic library name needed in output file.    
--dynamic-library-search-path,--dynamiclibrary-search-path,--dynamiclibrary-searchpath,--dynamiclibrarysearchpath,--shared-library-search-path,--sharedlibrary-search-path,--sharedlibrary-searchpath,--sharedlibrarysearchpath    
  Specify the dynamic library search path for dynamic library(Only available when dynamic library specified).    
--dynamic-library-search-path-with-subdir,--dynamic-library-searchpath-withsubdir,--dynamic-library-searchpath-withsubdir,--dynamiclibrary-searchpath-withsubdir,--dynamiclibrarysearchpath-withsubdir,--dynamiclibrarysearchpathwithsubdir,--shared-object-sea    
  Specify the dynamic library search path for dynamic library with subdirectory(Only available when dynamic library specified).    
--baseaddress,--startaddress,--base-address,--start-address    
  Specify the base address of the output file.    
--filealign,--file-align    
  Specify the file align of the output file(EFI File in Section,while ELF File in program header,default is 4KiB(4096 bytes))    
--nodeflib,--nodefaultlib,--no-deflib,--no-defaultlib,--nodeflibrary,--nodefaultlibrary,--no-deflibrary,--no-defaultlibrary    
  Disable the Default Library of the file(Only vaild in ELF Format File).    
--noextlib,--noexternallib,--no-extlib,--no-extlib,--noextlibrary,--noexternallibrary,--no-extlibrary,--no-externallibrary    
  Disable the External Library of the file(ELF is optional while EFI is forced).    
--bits,--file-bits,--filebits    
  Specify the bits of the output file    
--untypedbinaryalign,--untyped-binaryalign,--untyped-binary-align    
  Specify the align of the untyped binary.    
--untypedbinaryaddressable,--untypedbinary-addressable    
  Enable the offset equal to the real address of the binary(Must enable the untyped binary switch).    
--relocatable    
  Specify the relocatable type of ELF file(ELF Only)    
--sharedobject,--sharedlink    
  Specify the shared object(dynamic library) type of ELF file(ELF Only)    
--executable    
  Specify the executable type of ELF file(ELF Only)    
--core-file,--corefile,--core    
  Specify the Core type of ELF file(ELF Only)    
--fixed-address,--fixedaddress,--fixed-addr,--fixedaddr    
  Specify the fixed address option.    
--pie,--positionindependentexecutable,--position-independent-executable    
  Specify the PIE executable.    
--static-pie,--staticpie,--staticpositionindependentexecutable,--static-position-independent-executable    
  Specify the Static PIE executable(Default in executable ELF file).    
--efi-application,--uefi-application,--efiapplication,--uefiapplication,--efi-app,--uefi-app,--efiapp,--uefiapp    
  Specify the UEFI Application Type while set file type to EFI File.    
--efi-bootdriver,--uefi-bootdriver,--efibootdriver,--uefibootdriver,--efi-bootdrv,--uefi-bootdrv,--efibootdrv,--uefibootdrv    
  Specify the UEFI Boot Driver Type while set file type to EFI File.    
--efi-runtimedriver,--uefi-runtimedriver,--efiruntimedriver,--uefiruntimedriver,--efi-rundrv,--uefi-rundrv,--efirundrv,--uefirundrv    
  Specify the UEFI Runtime Driver Type while set file type to EFI File.    
--efi-rom,--uefi-rom,--efirom,--uefirom    
  Specify the UEFI Runtime Driver Type while set file type to EFI File.    
--input-arch,--inputarch,--input-architecture,--inputarchitecture    
  Specify the input architecture of the file.    
  Vaild Options:i386/ia32,x86_64/x86/amd64,arm/arm32/aarch32,arm64/aarch64,riscv32/rv32,riscv64/rv64,loongarch32/la32,loongarch64/la64    
--output-arch,--outputarch,--output-architecture,--outputarchitecture    
  Specify the output architecture of the file.    
  Vaild Options:i386/ia32,x86_64/x86/amd64,arm/arm32/aarch32,arm64/aarch64,riscv32/rv32,riscv64/rv64,loongarch32/la32,loongarch64/la64    
--entry,--entryname,--entry-name,--entry-symbol,--entrysymbol    
  Specify the entry name of the output file.    
--script-path,--scriptpath,--linker-script-path,--linker-scriptpath,--linkerscriptpath,--linker-script,--linkerscript    
  Specify the Linker Script Path(Otherwise use the internal linker script).    
--script-path-default,--scriptpath-default,--linker-script-path-default,--linker-scriptpath-default,--linkerscriptpath-default,--linker-script-default,--linkerscript-default    
  Using the default linker script in internal program(if the linker script does not specified,same as no command about linker script).    
--gnu-linux,--gnulinux,--gnu,--linux    
  Specify the ELF File Operating System to Linux(ELF File Only).    
--application,--app    
  Specify the EFI File Format to UEFI Application Type(EFI Type must be set for being vaild).    
--boot-driver,--bootdriver,--boot-drv,--bootdrv    
  Specify the EFI File Format to UEFI Boot Driver(EFI Type must be set for being vaild).    
--runtime-driver,--runtimedriver,--run-drv,--rundrv    
  Specify the EFI File Format to UEFI Runtime Driver(EFI Type must be set for being vaild).    
--efi,--uefi    
  Specify the output file is EFI File.    
--untyped-binary-align,--untypedbinaryalign,--untypedbinary-align    
  Specify the untyped binary file align with the following value.    
--disablefilesymbol,--disable-filesymbol,--disable-file-symbol    
  Disable the File Symbol of the Output File.    
--disablesectionsymbol,--disable-sectionsymbol,--disable-section-symbol    
  Disable the Section Symbol of the Output File.    
--interpreter-need-function,--interpreter-needfunction,--interpreterneedfunction--interpret-need-function,--interpret-needfunction,--interpretneedfunction    
  Specify the Demanded Function in the interpreter to call(Default is _dl_runtime_resolve.    
--gotenable,--got-enable    
  Enable the GOT(Global Offset Table) Section as the symbol of the file.    
--gotalias,--got-alias    
  Set the GOT(Global Offset Table) Section Alias as a symbol(Must Enable the GOT Symbol).    
  Default GOT Alias is _GLOBAL_OFFSET_TABLE_    
--dynamicenable,--dynamic-enable    
  Enable the Dynamic Section as the symbol of the file(Must in ELF File).    
--dynamicalias,--dynamic-alias    
  Set the Dynamic Section Alias as a symbol(Must Enable the Dynamic Symbol and in ELF File).    
  Default Dynamic Alias is _DYNAMIC    
--debug,--enable-debug,--enabledebug    
  Set the Debug Mode of the Output File(When in ELF File Format it is vaild).    
--shared-library-name,--shared-libraryname,--sharedlibraryname    
  Set the ELF Format Shared Library Internal Name for Dynamic Linking(ELF Only)    
--enable-ver,--enablever,--enable-version,--enableversion    
  Enable the Version of the ELF Format Files.    
--generate-version,--genversion    
  Generate a version specified for the File(ELF File Format Only).    
--generate-linker-sign,--gen-linker-sign    
  Generate a sign of the linker(Automatically be unild version 0.0.4,ELF File Format Only)    
--generate-custom-sign,--gen-custom-sign    
  Generate a custom sign for the output file(ELF File Format Only)    
--implicit-section-address,--implicitsection-address,--implicitsectionaddress    
  Enable the Implicit Section Changes with Section Name and its Address(Such as .hash,.gnu.hash,.dynsym,.dynstr,.dynamic,.got,.got.plt,any sort of .rela,.rel,.relr,except .symtab,.strtab,.shstrtab cannot to be changed).    
--implicit-section-maxsize,--implicitsection-maxsize,--implicitsectionmaxsize    
  Enable the Implicit Section Changes with Section Name and its Maximum Size(Such as .hash,.gnu.hash,.dynsym,.dynstr,.dynamic,.got,.got.plt,any sort of .rela,.rel,.relr,except .symtab,.strtab,.shstrtab cannot to be changed).    
--help    
  Show the help of the unild.    
    