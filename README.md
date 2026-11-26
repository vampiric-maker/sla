# Espada do Tempo — Forge 1.20.1

## Requisitos
- Minecraft Java Edition 1.20.1
- Minecraft Forge 47.2.0
- Java 17
- Gradle instalado (ou importar o projeto no IntelliJ IDEA/Eclipse com suporte a Gradle)

## Funcionalidades
- Espada sem desgaste (não possui barra de durabilidade).
- 7 pontos de dano por ataque.
- Velocidade II enquanto equipada na mão principal.
- Acerto com a espada: tenta paralisar o alvo por 7 segundos.
- Clique direito na mão principal: paralisa todas as outras criaturas vivas na mesma dimensão por 3 segundos.
- Recarga do especial: 30 segundos.

## Compilar
No Windows, abra o terminal nesta pasta e execute:
```bat
gradle build
```
O arquivo compilado, se o build terminar com sucesso, ficará em `build\libs\`.

## Instalar
1. Instale Java 17 e Forge 1.20.1 (47.2.0).
2. Coloque o JAR compilado na pasta `.minecraft\mods`.
3. Inicie o perfil Forge 1.20.1.

## Observações da primeira versão
- O modelo é um item 3D simples construído com a textura pixel-art original; pode ser substituído por um modelo Blockbench mais detalhado.
- O especial afeta entidades vivas na mesma dimensão; não afeta outras dimensões.
- A paralisia de jogadores é aplicada no servidor. Teste em servidor dedicado antes de usar em um servidor público.
- Este pacote contém o código-fonte; o JAR ainda precisa ser compilado e testado no ambiente Forge.

## Compilar automaticamente pela nuvem (sem instalar Java/Gradle no celular)
1. Extraia o ZIP.
2. Crie um repositório no GitHub (New repository).
3. Envie todos os arquivos e pastas extraídos para a raiz do repositório. Inclua a pasta `.github/workflows`.
4. Abra a aba **Actions** do repositório.
5. Abra **Compilar Espada do Tempo** e toque em **Run workflow** (ou aguarde após enviar os arquivos).
6. Quando terminar, abra a execução concluída e baixe **Artifacts** → `espada-do-tempo-jar`.
7. Extraia o ZIP do artifact; dentro dele estará o `.jar` para colocar em `.minecraft/mods`.

Se a compilação falhar, compartilhe o trecho vermelho do log para corrigirmos.
