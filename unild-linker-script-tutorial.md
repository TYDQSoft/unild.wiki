# Linker Script in unild Guidance          
## Preface of the Linker Script in unild Help          
unild is the Universial Linker eDitor,which can link the ELF object file with linker script.UEFI File and Untyped Binary File is also supported as a target not the host while the input file must be ELF Format files.For comprehend the Guidance simply,this article will call Linker to refer to unild,and the elf object file and archive file contains elf object files will be collectively called elf object files.          
As a freshman of the unild,you will use commands and linker scripts same as using GNU ld.          
However, don't use unild as you do when you are using GNU ld famliy, unild have its linker script grammar and it is not compatible to the GNU ld/ld.lld/mold Linker Script grammar.          
To introduce unild grammar,you must have a distinct mind that unild isn't other linkers and having its grammar for itself.unild linker script grammar and keywords are not same as the other linkers.          
## Tip 1:Value Expression          
The Value of the Linker Script in unild can be Hexdecimal or Decimal,which is Hexdecimal 0x10/0X10/$10 being same as the Decimal Value 16(0x/0X/$ are hexdecimal sign of the expression).          
## Tip 2:Suspension points(...)          
The suspension points in unild indicates that multiple parameters(unlimited parameters) can be push to the keywords to execute.          
## Tip 3:Square Brackets []          
The Value in Square Brackets manifests the demanded format,any other format is not correlated to the specified format.          
Caution of the Linker Script of unild          
All Linker Script keywords in the unild are not case sensitive,but the following values of the keywords are case sensitive.The keywords of the unild using will be listed below and details will be introduced.          
## Chapter 1.Switches of the Linker Script           
These switches are listed as the switches of the linker function,and these switch don't check its parameter due to its parameters are invaild:          
noexecstack/noexecutablestack           
Can add executable stack checking function to the Linux ELF loader,Only when the linker link the object file to the ELF Format(Default Format).          
pie          
Enable the switch of the linker, invoking the linker to link the object file to the PIE(Position-independent Executable).          
static_pie/staticpie          
Same as the pie option, but the interpreter itself is empty,and it is the default executable type of the linker.          
disablefilesymbol/disable_filesymbol/disable_file_symbol          
Delete all the file symbol of the output file(if you want to output untyped binary file,it should be ignored).          
disablesectionsymbol/disable_sectionsymbol/disable_section_symbol          
Delete all the section symbol of the output file(if you want to output untyped binary file,it should be ignored).          
nogotwritable/gotnotwritable/got_notwritable/got_readonly/gotreadonly        
Disable the writable GOT of the ELF Format File,make the GOT not be written by external codes.        
gotwritable/got_writable        
Enable the writable GOT of the ELF Format File,make the GOT be writable by external codes.        
gotnocheck/got_nocheck/nocheckgot/nocheck_got        
Got situation will be unchecked when this signal defined.        
nodeflib/nodefaultlib/nodefaultlibrary          
Enable the No Default Library of the Operating System Switch of the ELF Format File.          
noextlib/noexterallib/noexterallibrary          
Enable the No External Library Switch,will check the object file if the object file needs external library.It will also enable the No Default Library if the file is the ELF Format file.          
got_enable/gotenable          
Enable the GOT(Global Offset Table) Symbol in the output file.          
dynamic_enable/dynamicenable          
Enable the Dynamic Section Symbol in the output file,but the file must be ELF format file only.          
debug_enable/debugenable          
Enable the Debug Section in the output file(must be ELF format file only).          
version_enable/versionenable/verenable/ver_enable          
Enable the Version Section in the output file(must be ELF format file only).          
sharedobject/sharedlibrary          
Set the ELF Format File Type to the Shared Object/Dynamic Library ELF.          
relocatable          
Set the ELF Format File Type to the Relocatable File ELF(Not the executable file but a kind of ELF object file).          
core          
Set the ELF Format File Type to the Core File ELF.          
executable          
Set the ELF Format File to the executable(if the executable have no fixed address,it will auto-translate to the static-PIE,same as the static_pie switch)          
symbolic          
Set the ELF Format File to be symbolic,invoking the linker set the file to be symbolic.          
nosymbol/deletesymbol/delete_symbol/stripsymbol/strip_symbol/discardsymbol/discard_symbol          
Delete All the Symbol of the Output File,being Vaild in ELF Format and EFI Format(UEFI Format) File.          
startonentry/start_onentry/start_on_entry          
Set the entry on the start address of the homologous section.          
linkall/nosmartlink/nosmartlinking/nosmart          
Maintain all unused section of the file.          
untypedbinary/untyped_binary          
Set the output file format is binary.          
smartlinking/smartlink/smart          
Delete all the unused section of the file.          
linux/gnulinux/gnu          
Set the ELF Operating System as the GNU/Linux.          
efiapplication/efi_application/efi_app/efiapp/uefi_application/uefiapplication          
Set the Output File Format to the UEFI Application.          
efirom/efi_rom/uefirom/uefirom          
Set the Output File Format to the UEFI ROM.          
efibootdriver/efi_bootdriver/efi_boot_driver/efibootdrv/efi_bootdrv/efi_boot_drv/uefi_boot_driver/uefi_bootdriver/uefibootdriver          
Set the Output File Format to the UEFI Boot Driver.          
efiruntimedriver/efi_runtimedriver/efi_runtime_driver/efiruntimedrv/efi_runtimedrv/efi_runtime_drv/uefi_runtime_driver/uefi_runtimedriver/uefiruntimedriver          
Set the Output File Format to the UEFI Runtime Driver.          
entryasstart          
Set the entry as the start of the section comprising the entry.        
generatelinkersign(Must be 0.0.4.2+ can use this switch)    
Generate the linker sign after you set this switch.      
## Chapter 2.Attributes of the Linker          
These are attributes of the linker to link,having at least one case-sensitive value to set the attributes of the linker to link directly corresponding output file,which is opposite to the directives of the Chapter 1.          
gotalias/got_alias(alias string)          
Set the GOT(Global Offset Table) alias for the .got section.          
dynamicalias/dynamic_alias(alias string)          
Set the Dynamic Section alias for the .dynamic section,Only Vaild when trying to link to the ELF Format File.          
sharedlibraryname/shared_library_name/sharedlibrary_name(library name string)          
Set the Shared Library Name of the Shared Library ELF(Only vaild when the ELF Format File is Shared Object).          
filealign/file_align(file align value)          
Set the File Align of the EFI File of Sections or ELF Format File in Program Header.          
untypedbinaryalign/untypedbinary_align/untyped_binary_align(binary align value)          
Set the Binary Align of the Untyped Binary File,Only vaild when the file is untyped binary file.          
baseaddress/base_address/startaddress/start_address(Address in the output file)          
Set the Base Address of the output file,indicate where the first section start from.          
entry/entryname/entry_name/entrysymbol/entry_symbol(Entry Symbol Name)          
Set the Entry Symbol of the Output File,linker will look for the symbol to confirm the offset of start the binary.          
interpreter/interp(interpreter file path1,...)          
Set the Interpreter path of the PIE ELF Executable and will checking every path until find vaild elf file,other type of ELF Format File cannot use this directive.          
interpreter_need_function/interpreter_needfunction/interpreterneedfunction/interp_need_function/interp_needfunction/interpneedfunction(function name string)          
Set the Interpreter Needed Function inside the interpreter,Default String is _dl_runtime_resolve,will be checked during the linking stage.          
dynamiclibrary/dynamic_library/sharedlibrary/shared_library(Library Name String,...)          
Set the Dynamic Library Needed for the Output ELF Format File,if it is path,the path will be extracted to the file name before the linking starts.          
dynamiclibrarysearchpath/dynamic_library_search_path/dynamic_library_searchpath/dynamiclibrary_search_path/dynamiclibrary_searchpath/sharedlibrarysearchpath/shared_library_search_path/shared_library_searchpath/sharedlibrary_search_path/sharedlibrary_searchpath(Path String,...)          
Set the Shared Library Search Path for the Output ELF Format File,without including the subdirectory.          
dynamiclibrary_search_withsubdir/dynamiclibrarysearch_withsubdir/dynamiclibrarysearchwithsubdir/sharedlibrary_search_withsubdir/sharedlibrarysearch_withsubdir/sharedlibrarysearchwithsubdir(Path String,...)          
Set the Shared Library Search Path for the Output ELF Format File,with including the subdirectory and then search for all the sub directory.          
bits/filebits/file_bits(value of bits)          
Set the File Bits of the Output File,Vaild is 32 or 64.          
output_architecture/outputarchitecture/output_arch/outputarch(Architecture String)          
Set the Output Architecture of the File,Vaild Architecture is i386/ia32,x86/x86_64/amd64,arm/arm32/aarch32,          
arm64/aarch64,riscv32/rv32,riscv64/rv64,loongarch32/la32,loongarch64/la64.          
input_architecture/inputarchitecture/input_arch/inputarch(Architecture String)          
Set the Input Architecture of the File,Vaild Architecture is i386/ia32,x86/x86_64/amd64,arm/arm32/aarch32,          
arm64/aarch64,riscv32/rv32,riscv64/rv64,loongarch32/la32,loongarch64/la64.          
output_filename/outputfilename/output(Output File Name)          
Set the Output File Name of the Output File.If you have path,the linker will check the path existence.          
inputfile/input/input_file(Input File Name,...)          
Set the Input File Name for the Linker to link.Will vaildate the file existence.          
inputfilepath/inputpath/input_path/input_file_path/input_filepath(Input File Path,...)          
Set the Input File Path of the Linker to search for Object Files while not comprising sub-directory.          
inputpath_withsub/input_path_withsub/inputpathwithsub/input_pathwithsub/inputfilepath_withsub/input_file_path_withsub/input_filepath_withsub/inputfilepathwithsub/input_file_pathwithsub/input_filepathwithsub(Input File Path,...)          
Set the Input File Path of the Linker to search for Object Files while not comprising sub-directory.          
implicit_section_address/implicitsection_address/implicitsectionaddress(SectionName,SectionAddress,...(with Section Name and Section Address Pair))          
Set the Implicit Section Address with Implicit Section Name with its Address.         
genversion/generateversion(Version Content)(Must be 0.0.4.2+ can use this attribute)    
Generate the version with your specified version content in .version section.    
gencustomsign/generatecustomsign(customsignsectionname,customsigncontent)(Must be 0.0.4.2+ can use this attribute)    
Generate the custom sign with your specified custom sign content.    
implicit_section_maxsize/implicitsection_maxsize/implicitsectionmaxsize(SectionName,SectionMaximumSize,...(with Section Name and Section Maximum Size Pair))(Must be 0.0.4.2+ can use this attribute)          
Set the Implicit Section Maximum Size with Implicit Section Name with its Maximum Size.         
## Chapter 3.Section of the Linker         
The Sections of the Linker is the most important part of the Output file.Without Sections directives,the linker's function cannot be mastered.          
The Section Attribute definition is:          
Section/Sect/Sec(Attributes(...))          
Now Section Attributes will be introduced in the following sentences:          
1.Section Name:A Section Must have a name,indicate this is not another section.Any First Attribute except Address definition and Align definition will be the Section Name of the Section.However,some implicit section such as .hash,.gnu.hash,.symtab,.strtab,.shstrtab,.dynsym,.dynstr,.dynamic,.got,.got.plt,any sort of .rela,.rel,.relr will be generated automatically by the linker,who try to write these section name will obtain an error about special section cannot appear in Linker Script.          
2.Section Address and Align, Maximum Size:Optional Attributes,which is specified or automatically generated,with the format address/addr=[your address value,must be number]/align=[your align value,must be number]/maxsize/sectionmaxsize=[your maximum section size]     
3.keepwhenempty/maintainwhenempty, set the section to be maintained when empty.(Must be version 0.0.4.2+ to use this expression)    
4.musthavecontent/neededcontent/checkcontent, check the content existence in specified section.(Must be version 0.0.4.2+ to use this expression)     
5.absaddress/absoluteaddress, check the absolute address can't be changed while linking.(Must be version 0.0.4.2+ to use this expression)     
6.keeporgalign/keeporiginalalign/maintainorgalign/maintainoriginalalign, set the content align of the section to be come from the original linked section. (Must be version 0.0.4.2+ to use this expression)     
7.Other Section Attributes:          
Unforunately,to avoid the ambiguity,attributes must be single with dots dividing the at least two attributes.          
write/w:Set the Section to be writable.          
alloc/a/read/r:Set the Section to be readable.          
execute/e/x:Set the Section to be executable.          
info/i/information:Set the Section to be information section(Only When the output file is ELF Format File to be vaild).          
nobits/nobit/notinfile:Set the Section to be not in file section(Uninitialized,section size are not in the file,but the loader will generate the section size).          
tls/threadlocalstorage:Set the Section to be Thread Local Storage Section(Only When the output file is ELF Format to be vaild).          
note/n:Set the Section to be Note Section(Only When the output file is ELF Format to be vaild).          
noattribute:Set the Section to be Section without any attribute(Override the above options).        
For example,Section(.text,align=$1000,read) is correct while Section (read,align=$1000,.text) can be errorous due to the section name in output file is read not the .text.          
To direct the Linker to find the sections match the condition of the specified section,section must have the content to the linker for linking.          
Firstly, to complete a section expression,you should begin or bracket { as the begin and end/end;/end. or bracket } as the end.          
Secondly, you can use these four functions to the linker to analyze(Every function must be in one line,or will cause the error):          
1.offset/absoluteoffset/absoffset(offset value),set the offset of the section to specified           
2.reloffset/relativeoffset(relative offset value),set the relative offset of the section to its absolute offset.          
3.align/internalalign(align value),set the current offset to align to next merged sections from object file.          
4.*(section match mask(...)),set the condition of the section to be linked into this section.          
5.keep/maintain/preserve(section match mask(...)),set the condition of the section to be linked and protect all sections conditioned from the deletion of the unused sections.          
6.smart/useful(section match mask(...)),set the condition of the section to be linked and delete all sections conditioned but not used in the section.         
7.alignassection/sectionalign, set the alignment as section align (If the align of section is $8(0x08),this expression will be same as align $8(0x8)). (Must be version 0.0.4.2+ to use this expression)    
For Example,A section could be written as with correct format:          
`Section(.text,align=000,addr=0401000,read,write)          `  
`begin          `  
 `absoffset(000)          `  
 `*(.text.*)           `  
 `align(0)          `  
 `reloffset(000)          `  
 `smart(.text_n.*)     `  
 `alignassection         `  
`end; `           
## Chapter 4. annotation          
The unild software supports two types of the annotation,such as:          
1.One-line Annotation,such as #,//          
These two annotation is same:          
#Linker Script of the unild specified            
//Linker Script of the unild specified            
2.Multi-line Annotation,such as ###,/*/          
Those two annotaion below is same:          
`###          `  
 `Linker Script(unild only)          `  
`###          `  
`/*          `  
 `Linker Script(unild only)          `  
 `*/`            
This is a truly correct example of the Linker Script in unild,Please look it up and memorize these grammar.          
`#Linker Script for unild          `  
`Entry(_start)        `  
`BaseAddress(0400000)        `  
`FileAlign(000)        `  
`Section(.text,read,execute)        `  
`begin        `  
 `*(.text*)        `  
`end;        `  
`Section(.rodata,read)        `  
`begin        `  
 `*(.rodata*)        `  
`end;        `  
`Section(.data,read,write)        `  
`begin        `  
 `*(.data*)        `  
`end;        `  
`Section(.bss,read,write)        `  
`begin        `  
 `*(.bss*)        `  
`end;        `  
`Section(.fpcdata)        `  
`begin        `  
 `KEEP(.fpc,.fpc.n_version,.fpc.n_links)        `  
`end;        `  
`Section(.debug_frame)        `  
`begin         `  
 `KEEP(.debug_frame*)        `  
`end;        `  
`Section(.debug_info)        `  
`begin         `    
 `KEEP(.debug_info*)        `  
`end;        `  
`Section(.debug_line)        `  
`begin         `  
 `KEEP(.debug_line*)        `  
`end;        `  
`Section(.debug_aranges)        `  
`begin         `  
 `KEEP(.debug_aranges*)        `  
`end;        `  
`Section(.debug_ranges)        `  
`begin         `  
 `KEEP(.debug_ranges*)        `  
`end;        `  
`Section(.debug_abbrev)        `  
`begin         `  
 `KEEP(.debug_abbrev*)        `  
`end;        `  
