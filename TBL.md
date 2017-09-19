TBL - 문자열 테이블 String Table

    'Visual Basic
    Public Function ReadTBL(Stream As Stream) As String()
        Dim Reader As New BinaryReader(Stream)
        Dim Count = Reader.ReadUInt16()
        Dim Strings = New String(Count - 1) {}
        For i = 0 To Count - 
            Stream.Position = (i + 1) << 1
            Stream.Position = Reader.ReadUInt16()
            Strings(i) = Reader.ReadString()
        Next
        Return Strings
    End Function