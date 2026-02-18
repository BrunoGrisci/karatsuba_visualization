# Karatsuba Multiplication Visualizer

<p align="right">
  <a href="README.md">English</a> |
  <strong>Português (Brasil)</strong>
</p>

Karatsuba Multiplication Visualizer é uma ferramenta web educacional para estudar e comparar dois algoritmos de multiplicação inteira: o algoritmo escolar tradicional e o algoritmo de Karatsuba. A interface oferece execução passo a passo, contagem de operações, decomposição recursiva e destaque da linha de código em execução.

🔗 Demonstração ao vivo: https://brunogrisci.github.io/karatsuba  
🔗 Repositório no GitHub: https://github.com/BrunoGrisci/karatsuba_visualization

![Visão do Karatsuba Multiplication Visualizer](overview.png)

---

## Funcionalidades

- Ferramenta em página única com entrada principal em `karatsuba.html` e arquivos auxiliares em `karatsuba/`.
- Três abas sincronizadas: algoritmo escolar, algoritmo de Karatsuba e comparação de operações.
- Controles de execução com `Executar passo`, `Auto executar`, `Executar tudo`, seletor de velocidade e reinício de passos.
- Preparação de entrada com normalização para potência de 2 e geração aleatória com tamanho configurável.
- Derivação em grade de dígitos no algoritmo escolar, construída dígito a dígito, com linhas explícitas de carry e índice de profundidade.
- Decomposição hierárquica de Karatsuba com ramos `ac`, `bd` e `pq`, equações de retorno por nó e produtos cruzados descartados.
- Painel lateral com pseudocódigo e log de passos, sincronizados com o passo atual da execução.
- Painel de operações com total e contadores atuais de multiplicações e somas de um dígito.
- Aba de comparação de operações (tamanhos `1..256`) com tabela de médias e curvas interativas (toggles por algoritmo, por métrica, `n^2` e `n^1.58` independentes, tooltip de pontos e controles de zoom).
- Painéis recolhíveis e divisores arrastáveis para ajustar largura entre controles, visualização e algoritmo/log.
- Janelas sobrepostas para tabuada, ajuda rápida e referências.
- Interface bilíngue (Inglês / pt-BR), tema claro/escuro e links de créditos/referências no rodapé.

## Objetivos pedagógicos

- Tornar o processo de multiplicação inteira explícito e inspecionável.
- Contrastar o método escolar quadrático com a estratégia de divisão e conquista de Karatsuba.
- Mostrar onde Karatsuba elimina multiplicações cruzadas diretas e por que isso altera a complexidade.
- Conectar derivação simbólica, pseudocódigo e contagem operacional em uma única interface.
- Permitir uso didático bilíngue com troca imediata de idioma.

## Stack tecnológica

- HTML5
- CSS3 (estilização responsiva customizada)
- JavaScript Vanilla (ES6+)

## Estrutura do projeto

- `karatsuba.html`: página principal.
- `karatsuba/css/style.css`: estilos completos da interface.
- `karatsuba/js/i18n.js`: dicionários de localização (EN / pt-BR).
- `karatsuba/js/algorithms.js`: lógica dos algoritmos e geração dos passos.
- `karatsuba/js/main.js`: renderização da UI, controles e sincronização da execução.

## Uso

1. Abra `karatsuba.html` no navegador (ou sirva a pasta com um servidor estático).
2. Informe dois inteiros, opcionalmente escolha `Tamanho aleatório` e clique em `Aleatório`.
3. Clique em `Preparar` para normalizar as entradas (dígitos em potência de 2).
4. Escolha uma aba: `Algoritmo escolar`, `Algoritmo de Karatsuba` ou `Comparação de operações`.
5. Nas abas Escolar/Karatsuba, use `Executar passo`, `Auto executar` ou `Executar tudo` (com controle de velocidade).
6. Na aba de comparação, configure repetições e execute o benchmark para gerar tabela e curvas.

## Créditos

Desenvolvido por Prof. Bruno Iochins Grisci  
Departamento de Informática Teórica  
Instituto de Informática – Universidade Federal do Rio Grande do Sul (UFRGS)  
🔗 https://brunogrisci.github.io/  
🔗 https://www.inf.ufrgs.br/site/  
🔗 https://www.ufrgs.br/site/

## Nota de desenvolvimento

Esta ferramenta web foi criada com a assistência de IA Generativa (GPT-5.3-Codex).

## Referências

**Referências principais**
- Roughgarden, Tim. *Algorithms Illuminated: Part 1: The Basics.* Soundlikeyourself Publishing, 2017.
- Kleinberg, Jon; Tardos, Éva. *Algorithm Design.* Addison-Wesley (Pearson), 2005.

**Outras referências**
- Youtube - The Fastest Multiplication Algorithm: https://www.youtube.com/watch?v=frT1UPiJUO0
- Youtube - How a Russian student invented a faster multiplication method: https://www.youtube.com/watch?v=cCKOl5li6YM
- Wikipedia - Ancient Egyptian multiplication: https://en.wikipedia.org/wiki/Ancient_Egyptian_multiplication

**Veja mais algoritmos**
- https://github.com/BrunoGrisci/projeto-e-analise-de-algoritmos

## Licença

Este projeto está licenciado sob a MIT License.  
Você pode usar, modificar e redistribuir para fins acadêmicos e educacionais, desde que a devida atribuição seja mantida.  
Consulte o arquivo LICENSE para detalhes.

## Citação

Se você usar esta ferramenta em trabalhos acadêmicos (artigos, teses, relatórios técnicos ou material didático), cite como:

Grici, Bruno Iochins. *Karatsuba Multiplication Visualizer*. Ferramenta educacional web, 2026. Disponível em: https://github.com/BrunoGrisci/karatsuba_visualization

```bibtex
@misc{grisci_karatsuba_visualizer_2026,
  author       = {Bruno Iochins Grisci},
  title        = {Karatsuba Multiplication Visualizer},
  year         = {2026},
  howpublished = {\url{https://github.com/BrunoGrisci/karatsuba_visualization}},
  note         = {Educational web tool}
}
```

## Veja também

**Cashier's Algorithm Game**  
Web app: https://brunogrisci.github.io/cashiers  
Repository: https://github.com/BrunoGrisci/cashiers_algorithm_game  
Jogo educacional que compara as abordagens Gulosa e Programação Dinâmica para o problema de troco.

**Projeto e Análise de Algoritmos (INF05027/INF05028)**  
Repository: https://github.com/BrunoGrisci/projeto-e-analise-de-algoritmos  
Repositório de códigos e exemplos para as disciplinas INF05027 e INF05028 do Instituto de Informática da UFRGS.

**TM → PCP Domino Generator (tm2pcp)**  
Webtool: https://brunogrisci.github.io/tm2pcp  
Repository: https://github.com/BrunoGrisci/tm2pcp-webtool
