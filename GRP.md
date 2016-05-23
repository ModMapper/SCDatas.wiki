GRP파일의 해더는 프레임 갯수, 길이, 높이로 이루어져 있고
그 내용을 코드로 표시하면 아래와도 같습니다

'Visual Basic
Structure GRP_Header
    Dim FrameCount As UShort
    Dim Width As UShort
    Dim Height As UShort
End Structure

그리고 프레임의 갯수만큼 프레임들의 정보가 오는데
프레임의 위치와, 크기 그리고 프레임의 데이터 위치가 오게 되며
소스로 표현하면 아래와도 같습니다

'Visual Basic
Structure GRP_Frame
    Dim FrameX As Byte
    Dim FrameY As Byte
    Dim FrameWidth As Byte
    Dim FrameHeight As Byte
    Dim FrameOffset As Integer
End Structure

그리고 프레임 오프셋을 따라가 보면은 프레임의 데이터가
줄마다 나누어져 있으며 그 줄들은 압축되어 있습니다

아래 소스는 스트림을 통해 파일 데이터를 가져오며
프레임을 읽어 출력하는 함수입니다

'Visual Basic
'Imports System.Runtime.InteropServices;
'Imports System.Drawing.Imaging
'Imports System.Drawing
'Imports System.IO

Function ReadFrame(Stream As Stream, Offset As Integer, X As Byte, Y As Byte, Width As Byte, Height As Byte) As Bitmap
    Dim Lines() As UShort = New UShort(Height - 1) {}
    Dim Frame As New Bitmap(Width, Height, PixelFormat.Format8bppIndexed)
    Dim BData As BitmapData
    BData = Frame.LockBits(New Rectangle(X , Y, Width ,Height),ImageLockMode.WriteOnly,PixelFormat.Format8bppIndexed)
    Using Reader As New BinaryReader(Stream, System.Text.Encoding.Default, True)
        Stream.Position = Offset
        For i = 0 To Height - 1
            Lines(i) = Reader.ReadUInt16()
        Next
        For i = 0 To Height - 1
            Stream.Position = Offset + Lines(i)
            Marshal.Copy(Decompress(Reader, Width), 0, BData.Scan0 + (i * BData.Stride), Width)
        Next
    End Using
    Frame.UnlockBits(BData)
    Return Frame
End Function

Function Decompress(Reader As BinaryReader, Size As Integer) As Byte()
    Dim Data As New System.Collections.Generic.List(Of Byte)
    Dim Cmp As Byte
    While Data.Count < Size
        If Cmp < &H40 Then
            Data.AddRange(Reader.ReadBytes(Cmp))
            Continue For
        End If
        Dim Code As Byte = If(Cmp < &H80, Reader.ReadByte(), 0)
        For i = 0 To Cmp Mod &H40
            Data.Add(Code)
        Next
    End While
    Return Data.ToArray()
End Function

작성중... (Writing...)