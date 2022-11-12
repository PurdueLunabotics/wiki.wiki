Not sure where to put this, but I ran into a problem where I couldn't figure out how to make Solidworks give the mass of components within an assembly. This will output everything to a file so that you may do a similar analysis and create a Tree Map. You need to change two paths, the path of the assembly you're using and the output file. Sorry that that part is gross, I might fix that later.

```vba
'------------------------------------------------------
' Preconditions:
' 1. Verify that the specified assembly document to open
'    exists.
' 2. Open the Immediate window.
'
' Postconditions:
' 1. Specified assembly document opens.
' 2. Traverses the components in the assembly.
' 3. Examine the Immediate window.
'------------------------------------------------------
Option Explicit

Sub TraverseComponent _
(swComp As SldWorks.Component2, nLevel As Long, nDensity As Double, file As Integer)

    Dim vChildComp As Variant
    Dim swChildComp As SldWorks.Component2
    Dim swCompConfig As SldWorks.Configuration
    Dim swCompModel As SldWorks.ModelDoc2
    Dim swCompBody As SldWorks.Body2
    Dim sPadStr As String
    Dim arrSplitStrings1() As String
    'Dim nDensity As Double
    Dim vMassProps As Variant
    Dim i As Long

    For i = 0 To nLevel - 1
        sPadStr = sPadStr + "  "
    Next i
    
    Set swCompBody = swComp.GetBody
    Set swCompModel = swComp.GetModelDoc
    If swCompBody Is Nothing Then GoTo skip
        ' Calculate component material density
    
    nDensity = swCompModel.GetUserPreferenceDoubleValue(swMaterialPropertyDensity)

    Dim swMassPrps As Variant
    Set swMassPrps = swCompModel.Extension.CreateMassProperty()
    arrSplitStrings1 = Split(swComp.Name2, "/")
    
    Print #file, "Comp," & swComp.Name2 & ",Mass (kg)," & swMassPrps.Mass & ",SplitName," & Join(arrSplitStrings1, ",")
    
skip:
    vChildComp = swComp.GetChildren
    For i = 0 To UBound(vChildComp)
        Set swChildComp = vChildComp(i)
        TraverseComponent swChildComp, nLevel + 1, nDensity, file
        Debug.Print sPadStr & swChildComp.Name2 & " <" & swChildComp.ReferencedConfiguration & ">"
    Next i

End Sub

Sub main()

    Dim swApp As SldWorks.SldWorks
    Dim swModel As SldWorks.ModelDoc2
    Dim swAssy As SldWorks.AssemblyDoc
    Dim swConf As SldWorks.Configuration
    Dim swRootComp As SldWorks.Component2
    Dim bRet As Boolean
    Dim fileName As String
    Dim errors As Long
    Dim warnings As Long
    
    Debug.Print "AAAA"

    Set swApp = CreateObject("SldWorks.Application")

    Dim fileNo As Integer
    fileNo = FreeFile
    Open "M:\SOLIDTREEOUT1.txt" For Output As #fileNo
    

    ' Open assembly
    fileName = "M:\Grabcad\Lunabot 2022-2023\Robot 2021-2022 (read only)\copy2122D(DF)_ASM001_frameAndDrive.SLDASM"
    'fileName = "M:\Grabcad\Lunabot 2022-2023\Drivetrain\Testing\90degchaindrive\90DegChainDrive.SLDASM"
    Set swModel = swApp.OpenDoc6(fileName, swDocumentTypes_e.swDocASSEMBLY, swOpenDocOptions_e.swOpenDocOptions_Silent, "", errors, warnings)

    Set swConf = swModel.GetActiveConfiguration
    Set swRootComp = swConf.GetRootComponent3(True)
    Debug.Print "File = " & swModel.GetPathName

    ' Traverse components
    TraverseComponent swRootComp, 1, swModel.GetUserPreferenceDoubleValue(swMaterialPropertyDensity), fileNo
    
    Close #fileNo

End Sub
```