# Meu Primeiro Ambiente VR - Galeria de Esculturas

Projeto Final de Desenvolvimento de Metaverso
Web 3.0 | Residência em TIC 29 — Atividade Avaliativa

---

## Sobre o Projeto

Este é o meu primeiro projeto prático de Realidade Virtual (VR) feito no Unity. O objetivo da atividade era criar um ambiente virtual simples para aplicar os conceitos básicos de XR, como configuração do projeto, organização da cena e movimentação.

A ideia que escolhi foi montar uma galeria de esculturas focada na observação. É um espaço com iluminação mais escura e minimalista, onde coloquei diferentes estátuas 3D e um efeito contínuo de chuva para criar uma atmosfera mais imersiva e misteriosa.

## Tecnologias e Configurações

- Engine: Unity (2022.3.x LTS)
- SDK: Meta XR SDK
- Plataforma Alvo: Android (Meta Quest)
- Pipeline de Renderização: URP ou Built-in (dependendo da configuração inicial)
- Suporte a VR: XR Plugin Management com Oculus ativado.

## O que tem na cena

Tentei manter a cena leve e bem organizada. Os principais elementos que coloquei foram:

1. Chão e Paredes: Modelos simples que formam o espaço fechado da galeria, com um chão texturizado em grid.
2. Esculturas: Diferentes estátuas 3D, incluindo bustos clássicos e a Estátua da Liberdade, que servem como o foco da experiência.
3. Pedestais: Bases simples para elevar as esculturas.
4. Chuva: Um Particle System (sistema de partículas) nativo do Unity para simular a chuva caindo no ambiente.
5. Câmera VR (XR Origin): O jogador (câmera) começa no centro do espaço, pronto para olhar ao redor.

## Estrutura das Pastas

Para não deixar o repositório pesado, eu usei o arquivo .gitignore padrão do Unity. Isso significa que apenas as pastas essenciais do projeto subiram para cá:
- Assets/: Contém a cena principal, os modelos 3D, materiais e scripts.
- ProjectSettings/: Tem as configurações importantes do projeto, como as opções de Build e de VR.
- Packages/: Lista as dependências usadas.

## Como rodar o projeto

1. Faça o clone deste repositório para o seu computador.
2. Abra o Unity Hub, clique em "Add" (Adicionar) e selecione a pasta do projeto.
3. Quando o projeto abrir, vá na aba Project, abra a pasta "Assets/Scenes" e dê um duplo clique na cena principal.
4. Teste no PC: Basta dar Play. Como a movimentação inicial pode ser feita direto no PC, você pode usar o simulador do próprio XR SDK para movimentar a câmera com o mouse e teclado.
5. Teste no Óculos (Meta Quest): Vá em "File > Build Settings", garanta que a plataforma esteja em Android (com Texture Compression em ASTC) e clique em "Build And Run" com o óculos conectado.

---

## Autoria
Desenvolvido por Ed Carlos Russi
Atividade desenvolvida para a unidade de Introdução ao Metaverso.
