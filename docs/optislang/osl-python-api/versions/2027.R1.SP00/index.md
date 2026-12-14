# Introduction

optiSLang incorporates Python scripting for flexible generation and configuration of workflows for optimization and simulation. Python could be used to build up entire workflows and used in batch mode. It is also possible to modify existing workflows with the built-in Python-Console. Examples for Python scripting can be found (`[install_dir]/optiSLang/examples/02_python_examples`).

**Purpose**

The optiSLang Python Client API lets you programmatically:
- **Build optimization workflows** (multi-objective, single-objective, constrained)
- **Configure Design of Experiments (DOE)** for parameter studies
- **Run reliability & probabilistic analysis** (Monte Carlo, adaptive sampling)
- **Create surrogate models** (Response Surface Models, Metamodels)
- **Integrate CAE tools** (Abaqus, ANSYS, CATIA, LS-DYNA)
- **Automate post-processing** and result analysis

---

<a id="module-categories"></a>

## Module Categories

<a id="data-types"></a>

## 1. **Data Types**

Define the objects you work with — the fundamental building blocks:
- **py_os_parameter.md** – Individual design variables/parameters
- **py_os_criterion.md** – Objectives & constraints to optimize
- **py_os_design.md** – Complete design points (sets of parameter values)
- **py_project.md** – Project container holding designs, parameters, criteria
- **py_random_variables.md** – Stochastic distributions for reliability analysis
- **py_omdb.md** – The object model database (in-memory project state)
- **py_file_access.md** – Reading/writing project and result files
- **pyvariant.md** – Generic value type system

<a id="algorithms"></a>

## 2. **Algorithms**

The computational engines that do the actual optimization / analysis:

**Optimization Optimizers:**
- **PyNOA.md / PyNOA2.md** – Gradient-free evolutionary search
- **PyNLPQLP.md** – Gradient-based sequential quadratic programming
- **PySimplex.md** – Simplex method
- **amop.md** – Adaptive multi-objective optimization
- **PyOptimizerBase.md** – Base class for custom optimizers

**Design of Experiments:**
- **os_doe_py_export.md** – Full factorial, Latin hypercube, Sobol sequences
- **py_doe_settings.md** – DOE configuration options

**Surrogate Modeling:**
- **PyARSM.md** – ARSM (Adaptive Response Surface Method)
- **PyMemetic.md** – Memetic algorithm for surrogates

**Reliability Analysis:**
- **py_reliability_montecarlo.md** – Monte Carlo sampling for failure probability
- **py_reliability_adaptive.md** – Adaptive methods to reduce sample count
- **reliability.md** – General reliability utilities

<a id="kernel"></a>

## 3. **Kernel**

The core workflow execution engine:
- \*\*_optiSLang_Kernel.md\*\* – Principal API for creating/running projects
- \*\*_optiSLang_Actors.md\*\* – **6,778-line reference** documenting 50+ actor types

<a id="postprocessing"></a>

## 4. **Postprocessing**

Extract insights from completed runs:
- **py_monitoring_gui.md** – Real-time GUI monitoring during execution
- **py_monitoring_kernel.md** – Kernel-level monitoring callbacks
- **py_osl3binfile.md** – Read binary result files (.osl3bin format)

---

<a id="typical-workflows"></a>

## **Typical Workflows**

1. **Load a project** (py_project.md) with parameters and criteria
2. **Choose an algorithm** (Algorithm modules) based on your problem:
   - Multi-objective → AMOP
   - Single-objective with gradients → NLPQLP
   - Exploration/DOE → LHS, Sobol
   - Reliability → Monte Carlo or ARSM
3. **Create an actor** (_optiSLang_Actors.md) for that algorithm
4. **Configure settings** (algorithm-specific parameter tuning)
5. **Connect to CAE tool** (Abaqus/ANSYS actor) or custom code
6. **Run the workflow** via kernel API
7. **Analyze results** (postprocessing modules)

---

<a id="key-insights"></a>

## **Key Insights**

- **Modular design:** Data types → Algorithms → Kernel execution
- **Extensible:** Custom actors, algorithms, and integrations supported
- **Enterprise-grade:** Integration with professional CAE tools
  (Abaqus, ANSYS)
- **Automation-first:** Designed for scripting complex optimization
  campaigns
- **Probabilistic support:** Full reliability analysis alongside
  deterministic optimization

This is reference documentation meant to be searched and consulted alongside actual Python code you’re writing to automate optiSLang.
