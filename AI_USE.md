# AI Use Disclosure

In accordance with DSC 180A course guidelines, this document discloses how generative AI tools (Google Gemini) were used during the development of this project.

## Areas of AI Assistance
* **Debugging & Tool Configuration:** Diagnosed PLINK 2 execution errors, including resolving missing `--read-freq` constraints on small sample subsets (`tune_10.txt` / `test_10.txt`) and fixing sample ID alignment mismatches (`#IID` vs. `IID` indexing) between PLINK `.sscore` outputs and GeUVADIS expression matrices.
* **Code Refactoring & Edge-Case Handling:** Structured the chromosome-wide *cis*-eQTL OLS and P-value thresholding loop, adding zero-variance guardrails (`std > 1e-8`) to prevent `NaN` correlation errors on monomorphic test variants.
* **Documentation:** Assisted with formatting `README.md` setup instructions, `.gitignore` rules, and directory layouts.

## Independent Student Contributions & Verification
* All statistical modeling decisions, train/tune/test partitioning logic, biological interpretations, and final numerical results were designed, executed, and independently verified by the author.
