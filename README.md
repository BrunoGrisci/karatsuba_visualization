# Karatsuba Multiplication Visualizer

<p align="right">
  <strong>English</strong> |
  <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

Karatsuba Multiplication Visualizer is an educational webtool for studying and comparing two integer multiplication algorithms: the regular classroom algorithm and the Karatsuba algorithm. It provides step-by-step execution, operation counting, recursive decomposition, and code-line highlighting.

🔗 Live demo: https://brunogrisci.github.io/karatsuba  
🔗 GitHub repository: https://github.com/BrunoGrisci/karatsuba_visualization

![Overview of the Karatsuba Multiplication Visualizer](overview.png)

---

## Features

- Single-page webtool in `karatsuba.html` with assets in `karatsuba/`.
- Three synchronized tabs: Classroom algorithm, Karatsuba algorithm, and Operations comparison.
- Step execution controls with `Run step`, `Auto run`, `Run full`, speed selector, and reset.
- Input preparation with power-of-two normalization and random input generation with configurable random length.
- Digit-grid derivation for classroom multiplication, built digit by digit, with explicit carry rows and derivation depth index.
- Hierarchical Karatsuba decomposition with `ac`, `bd`, and `pq` branches, return equations per node, and explicit dropped cross-products.
- Side-by-side algorithm pseudocode and step log, both synchronized with the current execution step.
- Operations panel with total operations and current counters for one-digit multiplications and one-digit sums.
- Operations comparison benchmark (lengths `1..256`) with average table and interactive curves (algorithm toggles, metric toggles, independent `n^2` and `n^1.58`, point tooltips, zoom controls).
- Collapsible control/code panels and draggable splitters to resize control, visualization, and algorithm/log areas.
- Overlay windows for multiplication table, quick help, and references.
- Bilingual interface (English / pt-BR), light/dark theme toggle, and footer references/credits links.

## Pedagogical goals

- Make integer multiplication mechanics explicit and inspectable.
- Contrast the quadratic classroom method with Karatsuba’s divide-and-conquer idea.
- Show where Karatsuba removes direct cross multiplications and why this changes complexity.
- Connect symbolic derivations, pseudocode, and operational counts in one interface.
- Support bilingual classroom usage with immediate UI language switching.

## Tech stack

- HTML5
- CSS3 (custom responsive styling)
- Vanilla JavaScript (ES6+)

## Project structure

- `karatsuba.html`: main entry page.
- `karatsuba/css/style.css`: complete UI styling.
- `karatsuba/js/i18n.js`: localization dictionaries (EN / pt-BR).
- `karatsuba/js/algorithms.js`: algorithm logic and step generation.
- `karatsuba/js/main.js`: UI rendering, controls, stepping, and synchronization.

## Usage

1. Open `karatsuba.html` in a browser (or serve the folder with a static server).
2. Enter two integers, optionally choose `Random length`, and click `Random`.
3. Click `Prepare` to normalize inputs (power-of-two digit count).
4. Choose one tab: `Classroom algorithm`, `Karatsuba algorithm`, or `Operations comparison`.
5. For Classroom/Karatsuba tabs, use `Run step`, `Auto run`, or `Run full` (with speed control).
6. For Operations comparison, set repetitions and run the benchmark to generate the table and curves.

## Credits

Developed by Prof. Bruno Iochins Grisci  
Departamento de Informática Teórica  
Instituto de Informática – Universidade Federal do Rio Grande do Sul (UFRGS)  
🔗 https://brunogrisci.github.io/  
🔗 https://www.inf.ufrgs.br/site/  
🔗 https://www.ufrgs.br/site/

## Development note

This webtool was created with the assistance of Generative AI (GPT-5.3-Codex).

## References

**Main references**
- Roughgarden, Tim. *Algorithms Illuminated: Part 1: The Basics.* Soundlikeyourself Publishing, 2017.
- Kleinberg, Jon; Tardos, Éva. *Algorithm Design.* Addison-Wesley (Pearson), 2005.

**Other references**
- Youtube - The Fastest Multiplication Algorithm: https://www.youtube.com/watch?v=frT1UPiJUO0
- Youtube - How a Russian student invented a faster multiplication method: https://www.youtube.com/watch?v=cCKOl5li6YM
- Wikipedia - Ancient Egyptian multiplication: https://en.wikipedia.org/wiki/Ancient_Egyptian_multiplication

**See more algorithms**
- https://github.com/BrunoGrisci/projeto-e-analise-de-algoritmos

## License

This project is licensed under the MIT License.  
You are free to use, modify, and redistribute it for academic and educational purposes, provided proper attribution is given.  
See the LICENSE file for details.

## Citation

If you use this tool in academic work (papers, theses, technical reports, or teaching material), please cite it as:

Grici, Bruno Iochins. *Karatsuba Multiplication Visualizer*. Web educational tool, 2026. Available at: https://github.com/BrunoGrisci/karatsuba_visualization

```bibtex
@misc{grisci_karatsuba_visualizer_2026,
  author       = {Bruno Iochins Grisci},
  title        = {Karatsuba Multiplication Visualizer},
  year         = {2026},
  howpublished = {\url{https://github.com/BrunoGrisci/karatsuba_visualization}},
  note         = {Educational web tool}
}
```

## See also

**Cashier's Algorithm Game**  
Web app: https://brunogrisci.github.io/cashiers  
Repository: https://github.com/BrunoGrisci/cashiers_algorithm_game  
Educational game comparing Greedy and Dynamic Programming for the change-making problem.

**Projeto e Análise de Algoritmos (INF05027/INF05028)**  
Repository: https://github.com/BrunoGrisci/projeto-e-analise-de-algoritmos  
Repositório de códigos e exemplos para as disciplinas INF05027 e INF05028 do Instituto de Informática da UFRGS.

**TM → PCP Domino Generator (tm2pcp)**  
Webtool: https://brunogrisci.github.io/tm2pcp  
Repository: https://github.com/BrunoGrisci/tm2pcp-webtool
