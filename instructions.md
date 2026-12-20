# PhD research assessment: Learning and verification of interconnected dynamical systems

## Instructions

This is an open-resource take-home assessment. There are core tasks and optional advanced work. You can use Python, Julia, or another suitable language. You may consult literature, software documentation, and AI tools. Cite external sources and disclose AI use (tools, purposes, and material contributions). You are responsible for the correctness of everything submitted and should be prepared to explain and defend your work in a subsequent interview. Prioritize sound reasoning and reproducibility over elaborate implementations. Partial solutions with clear acknowledged limitations are welcome.

## Problem

Consider two thermally coupled zones (or rooms) in a building, with room temperatures $T_1$ and $T_2$. Let $x_i = T_i - 22$ denote temperature deviations in degrees Celsius, and let $a$ denote the ambient temperature deviation. Time is measured in hours. Cooling inputs $u_i$ and heat loads $d_i$ are normalized to temperature-rate units. The known model structure is

$$
\begin{aligned}
\dot x_1&=-0.6x_1+0.2x_2+0.4a-u_1+d_1+f(x_1),\\
\dot x_2&=0.2x_1-0.5x_2+0.3a-u_2+d_2.
\end{aligned}
$$

The local heat-generation function $f$ is unknown. The following are certified properties of the true function $f$, for all real arguments: $0.2 \leq f(x) \leq 1.4$; $f$ is nondecreasing; and $|f(x)-f(y)| \leq 0.3|x-y|$. All remaining model terms are known. The supplied datasets contain noise-free sampled trajectories of the true system under open-loop inputs. No derivatives or true function evaluations are supplied. See `data/README.md` for the format.

## Required core

### 1. Scientific computing and modeling

Implement a simulator accepting a candidate residual function, initial state, and input signals. Implement at least one elementary time integration method yourself and evaluate its accuracy using step refinement and/or comparison with a trusted solver. Use piecewise-constant inputs. Explain the numerical scheme and any important implementation decisions.

Since the true function $f$ is unknown, you may use any reasonable provisional function for testing your numerical simulator. Alternatively, you may complete the numerical accuracy assessment after learning $f_\theta$ in Task 2. The purpose of Task 1 is to assess numerical integration accuracy for a fixed model, not its accuracy in representing the true system.

### 2. Physics-informed learning

Learn the unknown local function using the training trajectories while retaining the known dynamics. Either derivative-based or trajectory-based learning is acceptable; explain your mathematical formulation, objective, decision variables, algorithm, and numerical choices.

Compare two models: an unconstrained learned residual and a residual that enforces at least one of the supplied physical properties of $f$. Keep their complexity reasonably comparable. Explain which properties are guaranteed by construction or proof, and which are only empirically observed or encouraged by a penalty in the loss function. Use validation data for model selection; reserve the test sets for final evaluation.

Evaluate one-step prediction and full-trajectory rollouts from the initial state on both test datasets. Report per-state RMSE or similarly justified metrics, representative plots, and a comparison of the residual functions and their physical properties. Discuss interpolation, extrapolation, and error accumulation. No particular accuracy threshold is required.

### 3. Safety verification

For this part, replace the open-loop cooling inputs with fixed feedback laws

$$u_1=1.2+0.3x_1,\qquad u_2=0.6+0.3x_2.$$

The ambient temperature and loads may vary with time within $a \in [0,2]$, $d_1,d_2 \in [0,0.2]$. Assume these signals are measurable and bounded. The safety region for $(x_1, x_2)$ is $S = [-2,2]^2$. Investigate whether trajectories initialized anywhere in $S$ remain there for all future time.

Use simulations of your learned models with varied initial states and disturbances, including boundary and adverse cases. Then provide an analytical or otherwise sound certified safety argument, or identify precisely why a certificate cannot be established. You may use the certified prior properties. Clearly distinguish simulation evidence, guarantees for the learned model, and guarantees for the unknown true system. Explain the implications of model error and numerical integration error. Specialized verification software is not required but is welcome.

## Optional advanced work

### 4. Compositional verification and contract design

Treat each zone as a separate dynamical block receiving the other zone's temperature as an input. Formulate local assume–guarantee contracts for safety, including initial conditions and disturbance assumptions. Verify the contracts independently and justify whether their feedback composition implies global safety. Address potential circular reasoning in the feedback interconnection.

Go beyond the fixed safety box: explore parameterized local intervals contained in $[-2,2]$ and find a compatible certified invariant box containing $[-0.5,0.5]^2$. Explain how you choose or optimize the intervals and assess conservatism.

### 5. Learning-enabled verification or controller design (optional additional challenge)

Change only the first feedback law to $u_1=0.95+0.3x_1$. Repeat the safety investigation. Can you exploit data and certified prior information to obtain a stronger sound certificate than the global range bound alone? A finite test-set error or sampled maximum is not automatically a uniform error bound. State any extra assumptions and numerical certification limitations.

Alternatively, formulate or solve a small optimization problem to reduce cooling energy by choosing feedback parameters while maintaining certified safety and nonnegative cooling on $S$. Explain the objective, constraints, and guarantee.

## Submission

Submit a concise technical report (suggested 4–6 pages excluding references and appendices), source code, environment/dependency information, and instructions to reproduce results. Include relevant figures, quantitative results, limitations, references, and AI-use disclosure. Indicate clearly which optional tasks you attempted. We will assess mathematical reasoning, computational correctness, learning methodology, verification soundness, reproducibility, and research judgment. Advanced work is not required for a strong core submission.
