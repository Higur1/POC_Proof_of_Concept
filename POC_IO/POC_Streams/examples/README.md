
# POC_Streams / examples

Exemplos de streams de bytes e de caracteres, do submódulo [POC_Streams](../README.md). A pasta [out](out) guarda os arquivos de entrada e saída usados por esses exemplos.

| Arquivo | O que faz |
|---|---|
| [BufferedReaderWriter.java](BufferedReaderWriter.java) | Escreve e lê texto com `BufferedWriter` e `BufferedReader` sobre `FileWriter` e `FileReader`, com `flush()` e charset UTF-8 |
| [ByteTransfer.java](ByteTransfer.java) | Transfere bytes de um `ByteArrayInputStream` para arquivo e para memória com `ByteArrayOutputStream` |
| [ConsoleReadApp.java](ConsoleReadApp.java) | Lê uma linha do console com `Scanner` e imprime a linha invertida |
| [FileIOStream.java](FileIOStream.java) | Copia um arquivo para outro em bytes com `FileInputStream` e `FileOutputStream` |
| [FileReaderWriter.java](FileReaderWriter.java) | Escreve e lê arquivo de texto com `FileWriter` e `FileReader` em UTF-8 |
| [IOOperations.java](IOOperations.java) | Classe utilitária usada pelos outros exemplos: leitura e escrita com `Reader`, `Writer`, `InputStream` e `OutputStream`, e transferência com buffer de 2 KB |
| [IOStreamReaderWriter.java](IOStreamReaderWriter.java) | Converte bytes em texto com `InputStreamReader` e texto em bytes com `OutputStreamWriter`, comparando os arrays de bytes |
| [PrintWriterApp.java](PrintWriterApp.java) | Escreve linhas e número formatado em arquivo com `PrintWriter` em UTF-8 |
| [ScannerApp.java](ScannerApp.java) | Lê um arquivo com `Scanner` usando `|` como delimitador |
| [StringReaderWriter.java](StringReaderWriter.java) | Escreve e lê texto em memória com `StringWriter` e `StringReader` |
| [TryWithResources.java](TryWithResources.java) | Escreve em arquivo com try-with-resources, que fecha o `FileWriter` automaticamente |
