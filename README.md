# 💣 Chinelo Virado

**Chinelo Virado** é um jogo mobile de Campo Minado desenvolvido com React Native. O projeto nasceu como um exercício prático de desenvolvimento mobile e lógica de programação, resultando em uma versão jogável do clássico jogo de estratégia e raciocínio.

O objetivo é simples: revelar todos os campos seguros sem detonar nenhuma mina. Para isso, o jogador deve interpretar as pistas numéricas, identificar possíveis armadilhas e utilizar bandeiras para marcar os campos suspeitos.

## Funcionalidades

- **Dificuldades:** três níveis de dificuldade (fácil, normal e difícil), com diferentes proporções de minas.
- **Tabuleiro dinâmico:** geração aleatória das minas e dimensionamento do campo conforme a tela do dispositivo.
- **Sistema de bandeiras:** marcação de campos suspeitos por meio de toque prolongado e acompanhamento das bandeiras utilizadas.
- **Revelação automática:** abertura de campos adjacentes quando uma região segura é descoberta.
- **Vitória e derrota:** identificação das condições de encerramento da partida, com revelação das minas em caso de explosão.
- **Nova partida:** reinicialização do tabuleiro para jogar novamente.

## Tecnologias

O projeto foi desenvolvido utilizando **React Native**, **React** e **JavaScript**, com implementação própria das principais regras e mecânicas do Campo Minado.

## Como executar

Para executar o jogo localmente, é necessário ter o Node.js, as dependências do React Native e um ambiente de desenvolvimento Android ou iOS configurado.

**1. Clone o repositório:**

```bash
git clone https://github.com/Beyaexe/CampoMinado--ReactNative.git
cd CampoMinado--ReactNative
```

**2. Instale as dependências:**

```bash
npm install
```

**3. Inicie o Metro Bundler:**

```bash
npm start
```

**4. Execute o aplicativo em outro terminal:**

Android:

```bash
npm run android
```

iOS (necessário macOS e Xcode):

```bash
npm run ios
```

O aplicativo poderá ser executado em um emulador ou dispositivo físico devidamente configurado.

> **Nota:** o projeto utiliza React Native 0.74. Por se tratar de uma versão anterior do framework, a execução em ambientes mais recentes pode exigir ajustes de compatibilidade.

## Sobre o desenvolvimento

O Chinelo Virado foi criado para aprofundar conhecimentos em React Native, componentes de interface, gerenciamento de estado e implementação de lógica de jogos.

A construção das mecânicas envolve manipulação de matrizes, distribuição aleatória de minas, identificação de campos adjacentes, revelação recursiva de regiões seguras e validação das condições de vitória e derrota.

Embora tenha começado como um projeto de estudos, o resultado é um jogo casual que pode ser executado e jogado normalmente em dispositivos compatíveis.
