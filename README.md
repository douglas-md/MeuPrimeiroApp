# Missão Prática 1 - A Primeira Construção na Forja ⚒️

## 📝 Sobre o Projeto
Este repositório contém a entrega da primeira missão prática da trilha de Flutter. O objetivo principal foi a configuração do ambiente de desenvolvimento, a criação de um projeto do zero via terminal e a experimentação com a estrutura básica de um aplicativo mobile.

## 🚀 O que foi desenvolvido
Seguindo o roteiro proposto, realizei as seguintes etapas:
- **Configuração de Ambiente:** Validação total através do `flutter doctor`.
- **Criação:** Geração do projeto `reino_mobile_app` via CLI.
- **Customização:** - Alteração do título da `AppBar` para "Meu Primeiro App".
  - Personalização do texto central com meu nome e saudação.
  - Modificação do esquema de cores (ThemeData).
  - Implementação de um botão simples na interface.

## 📸 Demonstração Visual
> **Nota:** Caso a imagem abaixo não carregue, você pode visualizar o resultado rodando o código presente na pasta `lib/`.

![Screenshot do Aplicativo](./imagemproj.png)

---

## 🧠 Reflexão Técnica e Aprendizado

### 1. Widgets: Stateless vs Stateful
Durante a pesquisa para esta missão, compreendi a diferença fundamental entre os dois tipos de Widgets:
* **StatelessWidget:** É um widget "sem estado". Ele é imutável, ou seja, uma vez construído, suas propriedades não mudam. É ideal para partes da interface que são puramente visuais e estáticas.
* **StatefulWidget:** É um widget "com estado". Ele possui um objeto de estado que permite que o widget seja redesenhado dinamicamente em resposta a interações do usuário ou mudanças de dados.

### 2. Desafios Encontrados
Minha maior dificuldade nesta etapa foi configurar as variáveis de ambiente (PATH) para que o terminal reconhecesse o comando flutter. Resolvi esse problema editando as variáveis de sistema e reiniciando o VS Code, o que me ajudou a entender melhor como o sistema operacional interage com os SDKs instalados.

---

## 🛠️ Como executar o projeto
1. Certifique-se de ter o Flutter instalado (`flutter doctor`).
2. Clone este repositório.
3. No terminal, execute:
   ```bash
   flutter pub get
   flutter run