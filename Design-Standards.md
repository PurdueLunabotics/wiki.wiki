# Naming Conventions
## Important Placeholders
### System Code [Code]
This is the code representing the system (and likely the folder) that the part or assembly is in.

D - Drivetrain  
DD - Drive  
DF - Frame  
E - Ex-Dep  
EE - Excavation  
ED - Deposition  
PH - P&H  
S - Software

### Part Type [Type]
This is an identifier to more clearly tell whether a file is an assembly or a part.

PRT - Part  
ASM - Assembly

### Number [Number]
A three-digit number that is unique to its system code.

### Common Name [CommonName]
A `camelCase` string that describes the file in any way unless otherwise restricted or specified below or by leadership. Do not use underscores.

## Top Level / Multi-Team Files
[Code 1]\_[Code 2]\_[Type]\_[Number]\_[CommonName]

The essence is to combine the relevant codes up front with underscores.  
CommonName should include the version number (v##) or date created (mm-dd-yy) at the end of the name or as the entire name.

## Subteam Assemblies
[Code]\_ASM\_[Number]\_[CommonName]  
OR  
[Code]\_[AssemblyCode]\_ASM

The Assembly Code is an optional code that leads may choose to use for differentiating and organizing assemblies with many layers.

## Subteam Parts
[Code]\_PRT\_[Number]\_[CommonName]  
OR  
[Code]\_[AssemblyCode]\_PRT\_[Number]\_[CommonName]

## Comercial-Off-the-Shelf (COTS) Parts

[SupplierCode]\_[CatalogNumber]\_[CommonName]

## Standard Parts (Fasteners)
[Size]-[Thread]x[Length]\_[FastenerDescription]