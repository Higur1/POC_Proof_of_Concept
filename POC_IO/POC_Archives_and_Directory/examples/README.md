
# POC_Archives_and_Directory / examples

Exemplos de arquivos e diretórios com `java.nio.file` e `java.io.File`, do submódulo [POC_Archives_and_Directory](../README.md). A pasta [txts](txts) guarda os arquivos de texto usados e gerados por esses exemplos.

| Arquivo | O que faz |
|---|---|
| [CopyMove.java](CopyMove.java) | Copia e move arquivo com `Files.copy()` e `Files.move()`, com e sem `StandardCopyOption.REPLACE_EXISTING` |
| [CreateDirectoryAndArchives.java](CreateDirectoryAndArchives.java) | Cria hierarquia de diretórios com `Files.createDirectories()` e arquivos com `Files.createFile()`, montando caminhos com `resolve()` |
| [FileApp.java](FileApp.java) | Usa a API legada `File`: verifica se é arquivo, se existe, nome, caminho absoluto, listagem e conversão entre `File` e `Path` |
| [FileDeletion.java](FileDeletion.java) | Exclui arquivo com `Files.delete()` e `Files.deleteIfExists()` |
| [FilesApp.java](FilesApp.java) | Inspeciona um caminho com `Files`: existe, é diretório, é arquivo regular, permissão de escrita e execução, link simbólico |
| [ListArchivesAndDirectory.java](ListArchivesAndDirectory.java) | Lista o diretório atual com `Files.newDirectoryStream()` e filtro glob, marcando o que é diretório |
| [PathApp.java](PathApp.java) | Monta caminhos com `Path.of()` e `resolve()` e obtém o caminho absoluto com `toAbsolutePath()` |
| [TempDirectory.java](TempDirectory.java) | Cria diretórios e arquivos temporários com `createTempDirectory()` e `createTempFile()`, no padrão do sistema e no diretório atual |
