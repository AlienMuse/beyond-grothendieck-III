<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453334"><img src="assets/banner.png" alt="Beyond Grothendieck III, The possibility of a common world: agreement without common ground. Seven glass cells: PART III, AGREEMENT, CΦC = ΦC; OPERATOR, CHALLENGE, Φ; OPERATOR, CLOSURE, C; ASSERTIONS, FORCED, ℋ(ℬ); THEOREM, PARITY, r_3(E_n^0), ≥ ⌈n/2⌉; THEOREM, REFINEMENT, 4 points suffice; THEOREM, PROBES, iff a retract" width="100%"></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453334"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25453334-1E5A88?style=flat" alt="DOI 10.5281/zenodo.25453334"></a>
  <a href="https://hexagonmath.org/abs/2612.05030"><img src="https://img.shields.io/badge/Hexagon-2612.05030-1E5A88?style=flat" alt="Hexagon 2612.05030"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/paper-CC%20BY%204.0-0A131E?style=flat" alt="Paper: CC BY 4.0"></a>
  <a href="LICENSE-CODE"><img src="https://img.shields.io/badge/code-Apache%202.0-0A131E?style=flat" alt="Code: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-536372?style=flat" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/preprint-December%202026-536372?style=flat" alt="Preprint, December 2026">
  <img src="https://img.shields.io/badge/pages-81-536372?style=flat" alt="81 pages">
  <img src="https://img.shields.io/badge/series-Beyond%20Grothendieck%20III%20of%20III-1E5A88?style=flat" alt="Beyond Grothendieck III of III">
  <a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
  <a href="https://wisemotif.ai"><img src="https://img.shields.io/badge/WiseMotif.ai-AI--native%20research-0A131E?style=flat" alt="WiseMotif.ai"></a>
  <br>
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <b><a href="paper/Beyond-Grothendieck-III.pdf">Read the paper</a></b> (0.6 MiB, 81 pages) ·
  <a href="https://doi.org/10.5281/zenodo.25453334">Zenodo</a> ·
  <a href="SHA256SUMS">Checksums</a>
</p>

<p align="center">
  The trilogy: <a href="https://github.com/AlienMuse/beyond-grothendieck-I">Part I — The generation of mathematical language</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-II">Part II — The geometry of mathematical agency</a> · <a href="paper/Beyond-Grothendieck-III.pdf">Part III — The possibility of a common world</a>
</p>

# Beyond Grothendieck III

***Beyond Grothendieck III. The possibility of a common world: agreement without common ground***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · Version 1.0.0 · December 2026 · doi:[10.5281/zenodo.25453334](https://doi.org/10.5281/zenodo.25453334)

A research paper of the GAI-MUA programme of WiseMotif.ai.

## Abstract

Three observers may each verify every comparison they are able to make and still share no assignment; and even when a common assignment exists, a choice made before the next question is known may have no continuation answering it. We study when observers are entitled to speak of a common world as their questions change. Let $\Phi$ assign to a family of possible assignments those from which every challenge, chosen after the current assignment is fixed, admits an admissible continuation, and let $C$ reconstruct a family of assignments from the componentwise ranges of its observations. The exact iteration and its reconstructed version agree at every step from every saturated input if and only if $\Phi$ preserves saturated families, equivalently $C\Phi C = \Phi C$; the first discrepancy can occur at any prescribed step $d \ge 2$. We characterize the existence of a least exact refinement of the observations, and four points already suffice for its failure. For prescribed assertions, those shared by every admissible design are exactly the intersections of the prescribed sets together with the singletons $\{a\}$ for which $a$ is separated from every other point by the prescribed assertions. We also quantify the cost of a larger language. Let $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$ be the even-weight class, and let $r_3(E_n^0)$ be the least number of auxiliary bits in a representation of $E_n^0$ by tables on at most three variables. For $n \ge 6$ one has $r_3(E_n^0) \ge \lceil n/2 \rceil$, with $r_3(E_6^0) = 3$ and $r_3(E_7^0) = 4$, whereas for ternary affine equations the minimum equals $n - 3$ for every $n \ge 3$. Finally, for presheaves on a small category, a new probe adds no distinguishing power beyond a given family of probes if and only if it is a retract of one of them.

## What this is

This repository holds one paper of the trilogy *Beyond Grothendieck*, version 1.0.0: Part III, *The possibility of a common world: agreement without common ground*. The three papers are the volumes of one work; each part takes from the earlier ones only the results it names, and recalls them where they are first needed. Together they answer three questions that structural unity leaves open: how a language acquires a new primitive; what an investigation costs; and whether several observers, whose vocabularies change, are entitled to a common world.

**Part I — The generation of mathematical language.** Grothendieck's structural method classifies structures once a vocabulary is available; it leaves unasked how the language of a problem is itself acquired. Part I isolates the first half of that question for finite implicational theories. Knowing the consequences of every old premise need not determine the consequences of a newly introduced predicate: the example that opens the paper exhibits this. For an implicational theory with model family $\mathcal{F}$ and a finite set $H$ of new predicates, the proper meet-irreducible models form an order $P = P(c)$. The maximal, that is extremal, conservative extensions by $H$ correspond bijectively to the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the models of the extension are the intersections of the sets $p \cup \lambda(p)$, and their number is $j(P)^{\lvert H\rvert}$, where $j(P)$ is the number of order ideals of $P$ (Theorem 1.1, proved in §3.5). Every conservative extension admits a canonical maximal strengthening $d^\sharp$, whose hidden answers are read from the envelope $U^\sharp(F) = \bigcap_{p \in P,\ F \subseteq p} U(p)$, the empty intersection being $H$; its answers on all old inputs agree with those of the original extension exactly when $U = U^\sharp$ (§3.7). When the condition holds the strengthening can still delete models; when it fails, a new implication with only old premises and a new conclusion becomes visible. The paper then asks which predicates a language must acquire before every further maximal addition can be defined by conjunction: a minimal solution names precisely the complements of principal ideals in $P$ that no old conjunction defines, at most $\lvert P\rvert$ new predicates suffice, and the supports of a minimal solution are unique up to permutation, even when exponentially many supports are missing (Theorem 7.5). Generative depth $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$ counts the observations reachable from a state $s$ in at most $r$ permitted moves; the expressive deficit $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$ is the number of one-letter extremal extensions in which the new letter is not a conjunction of old letters.

**Part II — The geometry of mathematical agency.** A proof records one route to a conclusion; it does not record what the investigation would have cost had the answer fallen otherwise. Part II gives a finite theory of that record. A maximal conservative extension of a finite implicational theory by one predicate is specified by an unknown up-set $U \subseteq P$ of the order of proper meet-irreducible models; the point query at $p \in P$ asks whether $p \in U$. After any consistent transcript of answers, with positive answers $Y$ and negative answers $N$, the surviving possibilities are the up-sets of the residual order $R = P \setminus ({\uparrow}Y \cup {\downarrow}N)$, and the bijection extends to an isomorphism of the cubical complexes whose cells record simultaneous changes (Theorem 4.5). The optimal worst-case number $d(R)$ of further queries therefore depends only on $R$ and satisfies the exact recursion $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$, with $d(\varnothing) = 0$ (Theorem 6.1). Certifying a proposed answer and identifying it can cost very differently: for a proposed answer $U$ the minimal positive and maximal negative points determine the certificate $L_U \cup H_U$ (Theorem 6.3). On $r$ disjoint four-point chains there are $5^r$ maximal extensions; each admits a certificate of at most $2r$ answers, whereas identification requires $3r$ queries in the worst case (§13). Without maximality, at least $\binom{n+1}{\lceil n/2\rceil}$ interventions may be necessary on a Boolean base with $n \ge 2$ letters, while $\lvert L\rvert - 1$ always suffice for a lattice $L$ of old models, even when every consequence of every old premise is known (§6; Theorem 12.5). For finite deterministic systems the paper characterizes the coarsest state partition preserving all future observations, with a distinguishing word $a_1 \cdots a_r$ as certificate (Theorem 8.2, Corollary 8.3).

**Part III — The possibility of a common world.** Three observers may each verify every comparison they are able to make and still share no assignment; and even when a common assignment exists, a choice made before the next question is known may have no continuation answering it. Part III studies when observers are entitled to speak of a common world as their questions change. A challenge $e\colon s \to t$ carries a relation $R_e$ of admissible continuations and is chosen after the current assignment is fixed; the operator $\Phi(X)_s = \{g \in G_s : \forall e\colon s \to t\ \exists g' \in X_t,\ (g, g') \in R_e\}$.

The reconstruction operator $C$ replaces the separate ranges of the observations at $s$ by the assignments realizing them, $C_s X_s = \bigcap_i p_{si}^{-1}(p_{si}(X_s))$. The exact iteration and its reconstructed version agree at every step from every saturated input if and only if $\Phi$ preserves saturated families, equivalently $C\Phi C = \Phi C$ (Theorem 1.1); the first discrepancy can occur at any prescribed step (Theorem 6.4). The paper characterizes the existence of a least exact refinement of the observations, and four points already suffice for its failure (Theorem 6.5). For prescribed assertions, those shared by every admissible design are exactly the intersections of the prescribed sets together with the singletons $\{a\}$ for which $a$ is separated from every other point by the prescribed assertions — the compulsory assertions $\mathcal{H}(\mathcal{B})$ (Theorem 6.7). For the even-weight class $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$, the least number $r_3(E_n^0)$ of auxiliary bits in a width-three representation satisfies $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$, with $r_3(E_6^0) = 3$ and $r_3(E_7^0) = 4$, whereas for ternary affine equations the minimum equals $n - 3$ for every $n \ge 3$ (§15, Theorem 15.6; §10, Theorem 10.3). Finally, for presheaves on a small category, a new probe adds no distinguishing power beyond a given family of probes if and only if it is a retract of one of them (Theorem 14.5).

## What the trilogy does and does not claim

The mathematical results of the three parts are proved in full. A subset is also checked by a proof assistant or by finite enumeration, and the appendices record what was checked and the limits of the check. The trilogy is explicit about the extent of its claims.

- **The objects are finite.** The three parts study finite implicational theories and their closure systems, finite orders and up-set lattices, finite safety games, and finite categories with their presheaves. Appendix B of Part I states exactly what survives when the alphabet is infinite and what fails.
- **No arithmetic conjecture is proved, and no foundational status is claimed.** Nothing in the trilogy bears on the truth of an arithmetic conjecture; the formal targets discussed in §5 of Part I and §1 of Part II are material for a mathematical comparison of statements. The work is “not a rival to schemes or to toposes, and nothing below is a foundation for either” (Part I, §1).
- **A philosophical sentence is asserted no more strongly than the theorem cited for it permits.** The trilogy keeps a three-tier discipline: a theorem with all hypotheses stated, a conditional statement whose hypothesis is named, or an explicit conjecture. Two mathematical conjectures close Part III (Conjectures 15.1 and 15.7); a philosophical conjecture about further intelligibility is stated in §16 of Part III, used in no proof and in no formal declaration. The philosophical claims are conditional on the theorems cited for them.
- **The computational checks are domain-limited.** The enumerations accompany the papers and are stated with their domains; the text says of its tests that they “do not establish any statement beyond their stated domains”, and it does not present a result as formalised unless the correspondence with the text is complete.
- **No physical claim is drawn.** The hidden-coordinate construction of Part III supplies no measurement of an extra dimension, and no claim is made that a stronger oracle is physically realisable.

## The architecture of the three parts

<p align="center">
  <img src="assets/flow.png" alt="Three columns, one per part. Part I, Language: L ⊔ H, P → 𝒫(H), d♯ and D_r(s). Part II, Agency: R ⊆ P, U ⊆ P, d(R). Part III, Common world: three reports, Φ and C, CΦC = ΦC. Arrows: generates inside a column, prices from I to II, compares from II to III. The column of Part III is highlighted" width="100%">
</p>

The figure reads from left to right. Three columns, one per part. In each column the question produces the object that answers it (the vertical arrow, *generates*). Part II prices the experiments of Part I (*prices*), and Part III compares observers whose vocabularies change (*compares*). The column of this paper is highlighted.

- **Part I — Language.** An old theory $L$ is extended by new predicates $H$; the object is the order $P$ of proper meet-irreducible models and the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the result is the extremal extensions, the canonical maximal strengthening $d^\sharp$ and generative depth.
- **Part II — Agency.** An investigator queries the residual order $R$; the unknown up-set $U \subseteq P$ is certified by $L_U \cup H_U$; the result is the exact minimax recursion $d(R)$, $5^r$ extensions with a $2r$ certificate against $3r$ queries, and the distinguishing word $a_1 \cdots a_r$.
- **Part III — Common world.** Observers verify every comparison they are able to make and still share no assignment; a challenge is chosen after the assignment is fixed and reconstruction $C$ acts from componentwise ranges; the result is the criterion $C\Phi C = \Phi C$, the compulsory assertions $\mathcal{H}(\mathcal{B})$, and the auxiliary bits $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$.

## The architecture of this part

Part III is sixteen sections and two appendices. The sections are taken in order.

**The question prior to discovery (§1).** Three observers may each verify every comparison they are able to make and still share no assignment; and even when a common assignment exists, a choice made before the next question is known may have no continuation answering it. The introduction separates the three origins of a failed synthesis — an incorrect deduction in a fixed language, an unjustified identification of two languages, a choice that depends on information available only later — states the principal results (Theorem 1.1) and distinguishes four meanings of existence.

**Constructing a world from comparisons (§2).** The readings surviving identification (Theorem 2.1); reduction to a common alphabet (Proposition 2.2); the largest common realization (Proposition 2.4); uniqueness of a joint account (Theorem 2.6).

**The obstruction carried by an overlap (§3).** Propagation on a join tree (Theorem 3.2).

**An algebra of incompatible identifications (§4).** The affine obstruction (Theorem 4.1); loss of local dimension (Proposition 4.2); minimum additional dimension (Theorem 4.5); protected observations (Corollary 4.6).

**Possible futures and the order of choice (§5).** Uniform extension (Theorem 5.2); a finite refutation (Theorem 5.3); a sufficient condition for pathwise reasoning (Proposition 5.6); a bound independent of the number of readings (Theorem 5.7).

**When separate reports determine a future (§6).** Exactness at every horizon (Theorem 6.1); the observations needed for one update (Proposition 6.2); an arbitrarily late observable error (Theorem 6.4); the obstruction to a least exact refinement (Theorem 6.5): four points already suffice for its failure; an assertion without its complement (Proposition 6.6); compulsory assertions (Theorem 6.7): for prescribed assertions, those shared by every admissible design are exactly the intersections of the prescribed sets together with the singletons $\{a\}$ for which $a$ is separated from every other point by the prescribed assertions.

**The price of a distinction (§7).** Three expressions for the cost of an observation (Theorem 7.1); sufficiency of current uncertainty (Theorem 7.3); a certificate of bounded memory (Proposition 7.4); an obstruction to merging (Corollary 7.5).

**The horizon of an expanding language (§8).** Realization at all scales (Theorem 8.1); compactness with changing instruments (Theorem 8.2); strategies in a language with no last stage (Corollary 8.3); the role of finite branching (Proposition 8.4); a tree with no computable branch (Theorem 8.5).

**When possibilities have weights (§9).** Where support reasoning stops (Proposition 9.1); a canonical distribution on a join tree (Theorem 9.2); odd error patterns (Theorem 9.3); a separating score (Proposition 9.5).

**The gain of a higher description (§10).** Order from the dual space (Theorem 10.1); the cost of local affine equations (Theorem 10.3): for $w = 3$ and $n \ge 3$ the price is $n - 3$ bits; a tree forced by equality (Theorem 10.4); what a bit on a cut has to mean (Theorem 10.8).

**When a new language answers an old question (§11).** Exact transfer under an arbitrary downstream test (Theorem 11.2); lifting all old moves (Theorem 11.3); cancellation in one direction (Proposition 11.5); alternation of old and new tests (Theorem 11.6).

**Designing a test that did not exist (§12).** The cost of an answer (Theorem 12.1); a shared new observation (Theorem 12.3); communication under revision (Theorem 12.5).

**What survives an invention (§13).** The cost of a choice without a preferred name (Theorem 13.1); recovering maps from probes (Theorem 13.3).

**A boundary that can be crossed again (§14).** What finite probes enforce (Theorem 14.1); every finite boundary can be strict (Theorem 14.2); no new test by splitting a retract (Proposition 14.4); a universal obstruction to a redundant observation (Theorem 14.5): for presheaves on a small category, a new probe adds no distinguishing power beyond a given family of probes if and only if it is a retract of one of them.

**Conjectures about the cost of a new language (§15).** Conjecture 15.1 (local representations of a parity law) and Conjecture 15.7 (uniqueness without an additional bit) are stated as conjectures. Theorem 15.3 (it suffices to search for individual witnesses); Theorem 15.6 (a strict bound for ternary encodings): for every $n \ge 6$ one has $r_3(E_n^0) \ge \lceil n/2 \rceil$, in particular $r_3(E_6^0) = 3$ and $r_3(E_7^0) = 4$, where $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$ is the even-weight class and $r_3(E_n^0)$ is the least number of auxiliary bits in a representation by tables on at most three variables.

**The future as a condition of mathematical identity (§16).** The end states a philosophical conjecture about further intelligibility: it is used in no proof and in no formal declaration.

**Appendices.** A: archive of computational files. B: terms and abbreviations.

| At&nbsp;a&nbsp;glance | Beyond Grothendieck III |
|---|---|
| Length | 81 pages, sixteen sections and two appendices |
| Subject | when observers whose vocabularies change are entitled to a common world |
| Central&nbsp;objects | a challenge, the operator $\Phi$, reconstruction $C$, saturated families, compulsory assertions $\mathcal{H}(\mathcal{B})$, auxiliary bits $r_3(E_n^0)$ |
| Main&nbsp;results | $C\Phi C = \Phi C$ (Theorem 1.1), an arbitrarily late error (Theorem 6.4), four points (Theorem 6.5), compulsory assertions (Theorem 6.7), auxiliary bits (Theorem 15.6), the retract criterion (Theorem 14.5) |
| MSC&nbsp;2020 | 68Q17, 18F20 (primary), 03B70, 05C15, 68Q60 (secondary) |
| Record | doi:[10.5281/zenodo.25453334](https://doi.org/10.5281/zenodo.25453334) |

## The figure of the banner

The banner is a design of the release, not a figure of the paper: seven glass cells on the aurora of the programme, each stating one object or theorem of the part and nothing else. Centre: PART III · AGREEMENT, $C\Phi C = \Phi C$. Around it, clockwise from the top: OPERATOR · CHALLENGE, $\Phi$; OPERATOR · CLOSURE, $C$; ASSERTIONS · FORCED, $\mathcal{H}(\mathcal{B})$; THEOREM · PARITY, $r_3(E_n^0)$, $\ge \lceil n/2\rceil$; THEOREM · REFINEMENT, 4 points suffice; THEOREM · PROBES, iff a retract. The left block carries the series, the title, the subtitle, the author, the version and the DOI. The banner carries no claim that the paper does not make.

## Contents of the repository

Every file of the repository. The directories generated by Git, the caches of Python and the seal file itself are not listed.

| Path | Contents |
|---|---|
| [`paper/Beyond-Grothendieck-III.pdf`](paper/Beyond-Grothendieck-III.pdf) | the paper, as deposited at Zenodo, byte for byte; 81 pages, 0.6 MiB |
| `README.md, README.zh-CN.md` | the English and the Chinese README, with the same sections and the same links |
| [`assets/banner.png`](assets/banner.png) | the banner, 7200 × 2700: seven glass cells on the aurora of the programme |
| [`assets/flow.png`](assets/flow.png) | the flow figure of the trilogy, 3200 × 1800, the column of this paper highlighted |
| [`assets/social-preview.png`](assets/social-preview.png) | the social preview, 1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | the citation record of the paper |
| [`LICENSE`](LICENSE) | the licence of the text, CC BY 4.0 |
| [`LICENSE-CODE`](LICENSE-CODE) | the licence of the code of this repository, tools/verify_seal.py, Apache License 2.0 |
| [`NOTICE`](NOTICE) | the licences, the attribution and the use of AI |
| [`SHA256SUMS`](SHA256SUMS) | the SHA-256 of the PDF |
| [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256) | the seal: the SHA-256 of every file of the repository |
| [`tools/verify_seal.py`](tools/verify_seal.py) | the verifier of the seal, Python 3 |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | the templates for an erratum and for a question (English) |

The LaTeX source is not kept in this repository; this repository distributes the text as the PDF deposited at Zenodo. The other two papers are in [`beyond-grothendieck-I`](https://github.com/AlienMuse/beyond-grothendieck-I) and [`beyond-grothendieck-II`](https://github.com/AlienMuse/beyond-grothendieck-II), each with its own README, banner and figure.

## How to verify

The paper: open [`paper/Beyond-Grothendieck-III.pdf`](paper/Beyond-Grothendieck-III.pdf). It is the file deposited at Zenodo, byte for byte, and its SHA-256 is in [`SHA256SUMS`](SHA256SUMS):

```sh
sha256sum -c SHA256SUMS                                   # Linux and macOS
certutil -hashfile paper/Beyond-Grothendieck-III.pdf SHA256  # Windows
```

The paper proves its statements in full. Appendix A records the archive of computational files (fibres at width two and the remaining bounded checks, the enumeration of compulsory-assertion families, fibres with an odd number of coordinates, the Lean declarations of Part III); §1.6 records the status of the claims. Conjectures 15.1 and 15.7 are stated as conjectures, and the philosophical conjecture of §16 is used in no proof. The computational checks are domain-limited: they do not establish any statement beyond their stated domains.

The release: every file of the repository, with its SHA-256, is listed in [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256). From the repository root, with Python 3:

```sh
python tools/verify_seal.py
```

It prints `seal check: PASS (15 files)` when the tree is the sealed one; any missing, changed or new file is reported and the exit code is 1. The seal was written when the repository was built and is rechecked before the repositories are exchanged; the PDF has SHA-256 `be97646a9ea160d63245a2d912db226014705281acca58eb47f24029104c1cb9`.

## Citation

```bibtex
@misc{Liu2026BeyondGrothendieckIII,
  author    = {Liu, Vincent},
  title     = {Beyond Grothendieck III. The possibility of a common world: agreement without common ground},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25453334},
  url       = {https://doi.org/10.5281/zenodo.25453334}
}
```

The other parts carry their own DOIs: Part I doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319) · Part II doi:[10.5281/zenodo.25453332](https://doi.org/10.5281/zenodo.25453332). The machine-readable record is [`CITATION.cff`](CITATION.cff).

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the research reported here was carried out throughout with AI assistance, including the GAI-MUA engine for reasoning and the discovery of mathematical structure, for search and for formal verification. The ideas, the framework and the theory originate with the author, who is responsible for the work; it is protected by copyright. This is the statement printed in the Declarations of the paper.

## Licence

The text of the paper is released under the Creative Commons Attribution 4.0 International licence ([`LICENSE`](LICENSE)), as printed on its copyright page and as deposited at Zenodo. The code of this repository, `tools/verify_seal.py`, is released under the Apache License 2.0 ([`LICENSE-CODE`](LICENSE-CODE)). The appendices describe the computational files and what they check.

<p align="center">© 2026 Vincent Liu · <a href="https://wisemotif.ai">WiseMotif.ai</a> · Beyond Grothendieck III of III · Version 1.0.0 · doi:10.5281/zenodo.25453334</p>
