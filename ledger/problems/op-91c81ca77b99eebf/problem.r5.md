---
id: "01M2M9FC6H8290J9PJ3S9MH1SW"
type: "Problem"
schemaVersion: "1.0"
revision: 5
createdBy: "01M1VDQX7KEACQQ8KY2HZ5DTFK"
createdAt: "2026-11-30T15:52:25.424Z"
role: "primary"
parentProblemId: null
parentClauseId: null
origin: "editor-formulated"
posed: null
areaIds: ["quantum-learning-and-tomography"]
topicIds: ["quantum-tomography","gaussian-quantum-information","one-shot-and-finite-blocklength-bounds"]
keywords: []
difficulty: "unrated"
verificationCost: "unrated"
relatedProblemIds: []
title: "Optimal single-copy tomography of fermionic Gaussian states"
aliases: ["op-91c81ca77b99eebf","op_91c81ca77b99eebf","01M2M9FC6H8290J9PJ3S9MH1SW"]
authoredCatalog: {"status":"Solved","sourcePath":"database/problems_json/op_91c81ca77b99eebf.json","record":{"schema":"qiqcop-zoo/record/3","id":"op_91c81ca77b99eebf","ulid":"01M2M9FC6H8290J9PJ3S9MH1SW","aliases":["op_91c81ca77b99eebf","01M2M9FC6H8290J9PJ3S9MH1SW","op-91c81ca77b99eebf"],"metadata":{"type":"Problem","schemaVersion":"1.0","revision":2,"createdBy":"01M1Q787QRVXGPCXG6KEQTF7N1","createdAt":"2026-09-16T05:01:48.625Z","role":"primary","parentProblemId":null,"parentClauseId":null,"origin":"editor-formulated","posed":null,"areaIds":["quantum-learning-and-tomography"],"topicIds":["quantum-tomography","gaussian-quantum-information","one-shot-and-finite-blocklength-bounds"],"keywords":[],"difficulty":"unrated","verificationCost":"unrated","relatedProblemIds":[]},"title":"Optimal single-copy tomography of fermionic Gaussian states","status":"Solved","fields":["Quantum Learning and Tomography"],"topics":["Quantum tomography","Gaussian quantum information","One-shot and finite-blocklength bounds"],"statement":"Can arbitrary mixed fermionic Gaussian states be learned to trace distance $\\varepsilon$ from $\\Theta(m^2/\\varepsilon^2)$ copies without measurements across copies?\n\nFor $m$ fermionic modes with Majorana operators satisfying $c_ac_b+c_bc_a=2\\delta_{ab}I$, let $\\mathcal G_m$ consist of the states\n\n\\begin{equation}\n\\rho=\\frac{e^{-K}}{\\operatorname{Tr}(e^{-K})},\n\\qquad\nK=\\frac{i}{4}\\sum_{a,b=1}^{2m}A_{ab}c_ac_b,\n\\qquad\nA^T=-A\\in\\mathbb R^{2m\\times2m},\n\\label{eq:91c8-1}\n\\end{equation}\n\nincluding their limiting pure states. Let $N_1(m,\\varepsilon)$ be the minimum worst-case number of copies needed to output $\\widehat\\rho\\in\\mathcal G_m$ with\n\n\\begin{equation}\n\\Pr\\!\\left[\\frac12\\|\\rho-\\widehat\\rho\\|_1\\leq\\varepsilon\\right]\\geq\\frac23.\n\\label{eq:91c8-2}\n\\end{equation}\n\nEach adaptive measurement may act on all modes of one copy and an ancilla, but no quantum memory may connect different copies. Is $N_1(m,\\varepsilon)=\\Theta(m^2/\\varepsilon^2)$ for the family in Eq.~\\eqref{eq:91c8-1} under the success criterion in Eq.~\\eqref{eq:91c8-2}?","source":"This precise formulation is editor wording based on the unresolved direction and limitations documented in the cited primary literature \\sourcecite{ref:91c8-bittel25}{Bittel25}\\sourcecite{ref:91c8-chen26}{Chen26}; it is not presented as a verbatim conjecture of those authors.","progress":["Bittel, Mele, Eisert, and Leone give an efficient single-copy covariance-learning protocol with\n  \\begin{equation}\nN_1(m,\\varepsilon)\n  =O\\!\\left(\\frac{m^4\\log m}{\\varepsilon^2}\\right)\n\\label{eq:91c8-3}\n\\end{equation}\n  at constant success probability. Their mixed-state guarantee, rather than their stronger pure-state guarantee, is the applicable upper bound here. See Theorems 5 and 21 of the arXiv version. \\sourcecite{ref:91c8-bittel25}{Bittel25}\n\nThe displayed definitions, constraints, and target bounds are recorded in Eqs.~\\eqref{eq:91c8-3}.","The July 2026 result of Chen and coauthors settles the unrestricted problem. If arbitrary collective measurements are allowed, its optimal copy count is\n  \\begin{equation}\nN_{\\mathrm{coll}}(m,\\varepsilon,\\delta)\n  =\\Theta\\!\\left(\\frac{m^2+\\log(1/\\delta)}{\\varepsilon^2}\\right),\n\\label{eq:91c8-4}\n\\end{equation}\n  where $\\delta$ is the failure probability. The lower bound already holds for pure Gaussian states, and therefore implies $N_1(m,\\varepsilon)=\\Omega(m^2/\\varepsilon^2)$. The upper construction uses operations across copies. \\sourcecite{ref:91c8-chen26}{Chen26}\n\nThe displayed definitions, constraints, and target bounds are recorded in Eqs.~\\eqref{eq:91c8-4}.","In July 2026, Chen et al. left open whether entangled measurements were necessary (Section 6). The bounds then available for single-copy measurements were those in Eq.~\\eqref{eq:91c8-5}:\n\\begin{equation}\n\\Omega(m^2/\\varepsilon^2)\n  \\leq N_1(m,\\varepsilon)\n  \\leq O(m^4\\log m/\\varepsilon^2).\n\\label{eq:91c8-5}\n\\end{equation}\n\\sourcecite{ref:91c8-bittel25}{Bittel25}\\sourcecite{ref:91c8-chen26}{Chen26}","In September 2026, Rubin reported the bounds in Eq.~\\eqref{eq:91c8-6} for $0<\\varepsilon\\leq1/3600$ and success probability $2/3$ (Theorem~1.1 and Remark~7.7):\n\\begin{equation}\n\\Omega(m^3/\\varepsilon^2)\\leq N_1(m,\\varepsilon)\\leq O(m^4/\\varepsilon^2).\n\\label{eq:91c8-6}\n\\end{equation}\nThe lower bound allows arbitrary adaptive single-copy measurements, fresh ancillas, and arbitrary output states, with no quantum memory between copies. It rules out the proposed quadratic rate even without the Gaussian-output requirement. \\sourcecite{ref:91c8-rubin}{Rub26} (\\href{https://github.com/Naixu-Guo/quantum-open-problems/pull/126}{GitHub \\#126})","Rubin's November 2026 preprint reports a matching upper bound (Theorem~5.1). For every $0<\\varepsilon\\leq1$, an adaptive single-copy protocol uses $O(m^3/\\varepsilon^2)$ copies and returns a Gaussian state within trace distance $\\varepsilon$ with probability at least $2/3$. The bound is uniform over the covariance spectrum, including pure modes, and needs no logarithmic factor. This gives the upper bound asked for in Conjecture~10.1 of the September preprint. \\sourcecite{ref:91c8-rubin-nov}{Rub26b}\\sourcecite{ref:91c8-rubin}{Rub26}"],"references":[{"key":"Bittel25","label":"ref:91c8-bittel25","tex":"L. Bittel, A. A. Mele, J. Eisert, and L. Leone, \"Optimal trace-distance bounds for free-fermionic states: Testing and improved tomography,\" \\emph{PRX Quantum} 6, 030341 (2025). \\href{https://doi.org/10.1103/pzx6-nkfb}{doi:10.1103/pzx6-nkfb}; \\href{https://arxiv.org/abs/2409.17953}{arXiv:2409.17953}."},{"key":"Chen26","label":"ref:91c8-chen26","tex":"S. Chen, M. Fanizza, F. Girardi, L. Lami, F. A. Mele, M. Walter, and F. Witteveen, \"Optimal tomography of bosonic and fermionic Gaussian states,\" arXiv preprint (2026), version 1, 13 July 2026. \\href{https://arxiv.org/abs/2607.11847}{arXiv:2607.11847}."},{"key":"Rub26","label":"ref:91c8-rubin","tex":"R. Rubin, \"Entangled measurements are necessary for optimal tomography of mixed fermionic Gaussian states and of bosonic Gaussian states near the vacuum,\" arXiv preprint, version 1, 19 September 2026. \\href{https://arxiv.org/abs/2609.23189v1}{arXiv:2609.23189v1}."},{"key":"Rub26b","label":"ref:91c8-rubin-nov","tex":"R. Rubin, \"Sample complexity of learning fermionic and bosonic Gaussian states with single-copy and entangled measurements,\" arXiv preprint (2026), version 2, 15 November 2026. \\href{https://arxiv.org/abs/2611.13428v2}{arXiv:2611.13428v2}."}],"comment":"The answer is no. For $0<\\varepsilon\\leq1/3600$, the two preprints give $N_1(m,\\varepsilon)=\\Theta(m^3/\\varepsilon^2)$. At the same trace distance and constant success probability, collective measurements need only $\\Theta(m^2/\\varepsilon^2)$ copies. Allowing arbitrary measurements on one copy at a time still costs a factor of order $m$ in the worst case. \\sourcecite{ref:91c8-rubin}{Rub26}\\sourcecite{ref:91c8-rubin-nov}{Rub26b}","contributors":[]}}
---
## Source

This precise formulation is editor wording based on the unresolved direction and limitations documented in the cited primary literature [Bittel25](https://doi.org/10.1103/pzx6-nkfb)[Chen26](https://arxiv.org/abs/2607.11847); it is not presented as a verbatim conjecture of those authors.

## Progress

Bittel, Mele, Eisert, and Leone give an efficient single-copy covariance-learning protocol with

$$
N_1(m,\varepsilon)
 =O\!\left(\frac{m^4\log m}{\varepsilon^2}\right)
\tag{3}
$$

at constant success probability. Their mixed-state guarantee, rather than their stronger pure-state guarantee, is the applicable upper bound here. See Theorems 5 and 21 of the arXiv version. [Bittel25](https://doi.org/10.1103/pzx6-nkfb)

The displayed definitions, constraints, and target bounds are recorded in Eqs. (3).

The July 2026 result of Chen and coauthors settles the unrestricted problem. If arbitrary collective measurements are allowed, its optimal copy count is

$$
N_{\mathrm{coll}}(m,\varepsilon,\delta)
 =\Theta\!\left(\frac{m^2+\log(1/\delta)}{\varepsilon^2}\right),
\tag{4}
$$

where $\delta$ is the failure probability. The lower bound already holds for pure Gaussian states, and therefore implies $N_1(m,\varepsilon)=\Omega(m^2/\varepsilon^2)$. The upper construction uses operations across copies. [Chen26](https://arxiv.org/abs/2607.11847)

The displayed definitions, constraints, and target bounds are recorded in Eqs. (4).

In July 2026, Chen et al. left open whether entangled measurements were necessary (Section 6). The bounds then available for single-copy measurements were those in Eq. (5):

$$
\Omega(m^2/\varepsilon^2)
 \leq N_1(m,\varepsilon)
 \leq O(m^4\log m/\varepsilon^2).
\tag{5}
$$

[Bittel25](https://doi.org/10.1103/pzx6-nkfb)[Chen26](https://arxiv.org/abs/2607.11847)

In September 2026, Rubin reported the bounds in Eq. (6) for $0<\varepsilon\leq1/3600$ and success probability $2/3$ (Theorem 1.1 and Remark 7.7):

$$
\Omega(m^3/\varepsilon^2)\leq N_1(m,\varepsilon)\leq O(m^4/\varepsilon^2).
\tag{6}
$$

The lower bound allows arbitrary adaptive single-copy measurements, fresh ancillas, and arbitrary output states, with no quantum memory between copies. It rules out the proposed quadratic rate even without the Gaussian-output requirement. [Rub26](https://arxiv.org/abs/2609.23189v1) ([GitHub #126](https://github.com/Naixu-Guo/quantum-open-problems/pull/126))

Rubin’s November 2026 preprint reports a matching upper bound (Theorem 5.1). For every $0<\varepsilon\leq1$, an adaptive single-copy protocol uses $O(m^3/\varepsilon^2)$ copies and returns a Gaussian state within trace distance $\varepsilon$ with probability at least $2/3$. The bound is uniform over the covariance spectrum, including pure modes, and needs no logarithmic factor. This gives the upper bound asked for in Conjecture 10.1 of the September preprint. [Rub26b](https://arxiv.org/abs/2611.13428v2)[Rub26](https://arxiv.org/abs/2609.23189v1)

## Comment

The answer is no. For $0<\varepsilon\leq1/3600$, the two preprints give $N_1(m,\varepsilon)=\Theta(m^3/\varepsilon^2)$. At the same trace distance and constant success probability, collective measurements need only $\Theta(m^2/\varepsilon^2)$ copies. Allowing arbitrary measurements on one copy at a time still costs a factor of order $m$ in the worst case. [Rub26](https://arxiv.org/abs/2609.23189v1)[Rub26b](https://arxiv.org/abs/2611.13428v2)

## References

**Bittel25** L. Bittel, A. A. Mele, J. Eisert, and L. Leone, "Optimal trace-distance bounds for free-fermionic states: Testing and improved tomography," *PRX Quantum* 6, 030341 (2025). [doi:10.1103/pzx6-nkfb](https://doi.org/10.1103/pzx6-nkfb); [arXiv:2409.17953](https://arxiv.org/abs/2409.17953).

**Chen26** S. Chen, M. Fanizza, F. Girardi, L. Lami, F. A. Mele, M. Walter, and F. Witteveen, "Optimal tomography of bosonic and fermionic Gaussian states," arXiv preprint (2026), version 1, 13 July 2026. [arXiv:2607.11847](https://arxiv.org/abs/2607.11847).

**Rub26** R. Rubin, "Entangled measurements are necessary for optimal tomography of mixed fermionic Gaussian states and of bosonic Gaussian states near the vacuum," arXiv preprint, version 1, 19 September 2026. [arXiv:2609.23189v1](https://arxiv.org/abs/2609.23189v1).

**Rub26b** R. Rubin, "Sample complexity of learning fermionic and bosonic Gaussian states with single-copy and entangled measurements," arXiv preprint (2026), version 2, 15 November 2026. [arXiv:2611.13428v2](https://arxiv.org/abs/2611.13428v2).
