<p align="center"><img src="docs/banner.svg" alt="Letrário" width="100%"></p>

<p align="center"><em>Treinar o ouvido, a mão e a memória: um caderno de exercícios de fonética e latim para quem estuda Letras.</em></p>

<p align="center"><a href="https://letrarioo.netlify.app"><strong>Abrir o Letrário →</strong></a></p>

> Este repositório é só a **apresentação** do projeto: explica o que o Letrário faz e como ele foi pensado. O código-fonte é fechado e não está aqui. Projeto independente, sem vínculo com universidade ou instituição de ensino.

## O que é

O **Letrário** é um site de treino para estudantes de Letras. Reúne exercícios de fonética (com o alfabeto fonético internacional, IPA) e de latim, um glossário, leituras abertas e alguns jogos, tudo em um só lugar.

Três regras desde o primeiro dia:

- **Gratuito e sem conta.** Nada de cadastro, anúncios ou rastreamento.
- **Seus dados ficam com você.** O progresso é guardado só no seu aparelho.
- **Funciona offline.** Dá para instalar no celular como um aplicativo.

## Como ele é

<p align="center">
  <img src="imagens/inicio-computador.png" alt="Início do Letrário no computador" width="62%">
  <img src="imagens/inicio-celular.png" alt="Início do Letrário no celular" width="22%">
</p>
<p align="center">
  <img src="imagens/glossario-computador.png" alt="Glossário no computador" width="62%">
  <img src="imagens/estante-celular.png" alt="Estante de treino no celular" width="22%">
</p>

## Como funciona

**1. Estante.** Os treinos ficam em uma estante de livros: Símbolos, Transcrição e outros módulos de Fonética e de Latim. Cada livro é uma sessão curta de perguntas, com correção na hora e explicação da resposta.

**2. Repetição espaçada.** As respostas alimentam um sistema de caixas (método de Leitner): o que você erra volta mais cedo, o que você domina volta mais devagar. O Painel mostra o que está em cada caixa, a meta do dia e as conquistas.

**3. Glossário.** Mais de 170 termos de fonética, fonologia, morfologia e latim, com busca sem acento, exemplos e ligação com o treino.

**4. Leituras.** Materiais abertos, sempre com a fonte indicada.

**5. Máquina de escrever.** Uma máquina de escrever virtual, com som e vibração no celular, para treinar a digitação de textos e de símbolos fonéticos.

**6. Jogos.** Xadrez, Letras Doces, sudoku, forca, caça-palavras e memória, para estudar sem perceber.

**7. Rádio e Lume.** Uma rádio com áudio espacial 8D para estudar ouvindo, e o Lume, uma coruja mascote que conversa, conta curiosidades de Letras e reage à rádio.

## Decisões de projeto

| Decisão | Por quê |
| --- | --- |
| Sem conta e sem servidor próprio | Privacidade e custo zero para quem usa |
| Dados só no aparelho | O progresso é de quem estuda |
| PWA com cache offline | Estudar no ônibus, sem internet |
| TypeScript puro, sem framework | Poucos bytes e carregamento rápido em celulares simples |
| Animações só com `transform` e `opacity` | Fluidez (meta de 55+ fps) em hardware modesto |
| Fontes próprias, sem CDN | Nada de terceiros em tempo de execução |
| Correção por regras e gabarito, sem IA em tempo de uso | Resultado previsível e funciona offline |
| Uso completo por teclado, tema claro e escuro | Acessibilidade |

## Stack

TypeScript, Vite, CSS próprio, Workbox (PWA), IndexedDB, Vitest. Mais de 300 testes automatizados.

## Status

Versão **0.1**, em fase de lançamento. O conteúdo ainda passa por revisão de pessoas de Letras, e os módulos Vogais, Consoantes e Variantes aparecem como "em breve" na estante.

## Feedback

Sugestões e erros de conteúdo são bem-vindos: abra uma *issue* neste repositório dizendo o que faltou ou o que está errado.

## Licença

© Smart LCS. Todos os direitos reservados. O código, o design e os textos do Letrário não podem ser copiados, redistribuídos nem usados para criar obras derivadas sem autorização por escrito. Este repositório contém apenas documentação de apresentação.

<p align="center">Desenvolvido por Smart LCS | Lucas</p>
