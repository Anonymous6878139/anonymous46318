# ⚖️ DSLaw: Dual-Structure Legal Case Retrieval Framework

---

## 📝 Overview

Welcome to the official repository of **DSLaw**! 🚀📚  

**DSLaw** is a unified **Legal Case Retrieval (LCR)** framework built to address one major pain point: the **poor adaptivity** of existing methods across diverse legal systems 🌍 (e.g., **codified statutes** in Civil-law vs. **judicial precedents** in Common-law).

✨ Our core innovation is the **Dual-Structure method**, which brings together:  
- **Hierarchical semantic modeling** 🧠  
- **Graph-based reasoning** 🕸️  

Concretely, DSLaw leverages an **Implicit Legal Tree** 🌲 for multi-layer semantic encoding and a **graph structure** to efficiently capture complex case relations. Experiments show DSLaw **outperforms state-of-the-art methods** 🎯 across cross-system LCR tasks, proving strong generalization.  

![DSLaw](figure/fig2.png)  
> 🔎 DSLaw framework at a glance:  
> 
> 1. **Legal Span Extraction (LSE)** ✂️  
>    Extracts meaningful spans from raw legal texts using keyword matching + LLMs.  
> 
> 2. **Hierarchical Semantic Encoder (HSE)** 🧩  
>    Builds an *implicit legal tree* by mapping embeddings into multi-layer discrete **codebook IDs**, refined by a **Residual-Aware Unit (RAU)**.  
> 
> 3. **Case Relation Learner (CRL)** 🔗  
>    Performs **hierarchical graph reasoning** among cases, charges, and codebook IDs using shared **GNNs**, producing the final case representation.

![DSLaw](figure/tab1.png)  
> 📊 Performance comparison:  
> 
> * **R** = Recall, **P** = Precision  
> * **GEAR** ❌ not evaluated on COLIEE2025 (needs structural features absent in common-law)  
> * **Bold** = best results 🥇, **Underline** = second-best 🥈  
> * DSLaw wins convincingly ✅ (one-tailed paired t-test + Bonferroni correction, $p < 0.05$).  

---

## 📁 File Structure

📂 `code/` → Implementation code  
📂 `data/` → Dataset examples  

Below is the directory structure diagram: 
```
├── code/                           # Code directory
│   ├── dataset_process/            # Dataset processing module
│   │   ├── COLIEE/                 # COLIEE dataset processing
│   │   │   ├── charges/            # Charge-related files
│   │   │   │   ├── COLIEE_charge_case.json
│   │   │   │   ├── COLIEE_charge_id.json
│   │   │   │   └── COLIEE_charges.json
│   │   │   ├── COLIEE_all_ids.json
│   │   │   ├── process_1.py        # Data preprocessing step 1
│   │   │   ├── process_2.py        # Data preprocessing step 2
│   │   │   ├── process_3.py        # Data preprocessing step 3
│   │   │   ├── process_test.py     # Test set processing
│   │   │   ├── process_train.py    # Training set processing
│   │   │   └── year_filter.json
│   │   ├── ELAM/                   # ELAM dataset processing
│   │   │   ├── charges/            # Charge-related files
│   │   │   │   ├── ELAM_charge_case.json
│   │   │   │   ├── ELAM_charge_id.json
│   │   │   │   └── ELAM_charges.json
│   │   │   ├── ELAM_all_ids.json
│   │   │   ├── process_1.py        # Data preprocessing step 1
│   │   │   ├── process_2.py        # Data preprocessing step 2
│   │   │   ├── process_3.py        # Data preprocessing step 3
│   │   │   ├── process_test.py     # Test set processing
│   │   │   └── process_train.py    # Training set processing
│   │   ├── LAW/                    # Law-related processing
│   │   │   ├── important_words_en.json
│   │   │   └── important_words_zh.json
│   │   └── README.md
│   ├── EvaluateCode/               # Evaluation code module
│   │   ├── README.MD
│   │   └── trecEval_auto.py        # Automatic evaluation script
│   ├── graph/                      # Graph neural network module
│   │   ├── main.py                 # Main entry point
│   │   ├── models.py               # Model definitions
│   │   ├── trainer.py              # Trainer
│   │   ├── utils.py                # Utility functions
│   │   ├── train/                  # Training scripts
│   │   │   ├── COLIEE/
│   │   │   │   └── run.sh
│   │   │   └── ELAM/
│   │   │       └── run.sh
│   │   └── README.md
│   └── rqvae/                      # Residual Quantized VAE module
│       ├── main.py                 # Main entry point
│       ├── datasets.py             # Dataset handling
│       ├── trainer.py              # Trainer
│       ├── utils.py                # Utility functions
│       ├── models/                 # Model definitions
│       │   ├── layers.py           # Network layer definitions
│       │   ├── rq.py               # Residual quantization
│       │   ├── rqvae.py            # RQ-VAE model
│       │   └── vq.py               # Vector quantization
│       ├── eval/                   # Evaluation scripts
│       │   ├── COLIEE_eval.ipynb
│       │   ├── COLIEE_gen.ipynb
│       │   ├── ELAM_eval.ipynb
│       │   └── ELAM_gen.ipynb
│       ├── COLIEE/                 # COLIEE dataset run scripts
│       │   └── run.sh
│       ├── ELAM/                   # ELAM dataset run scripts
│       │   └── run.sh
│       └── README.md
├── dataset/                        # Dataset directory
│   ├── COLIEE/                     # COLIEE dataset
│   │   ├── test/                   # Test set
│   │   │   ├── test_gt.trec        # Ground truth labels
│   │   │   ├── test_ids.json       # Test IDs
│   │   │   └── test_labels.json    # Test labels
│   │   └── train/                  # Training set
│   │       ├── train_gt.trec       # Ground truth labels
│   │       ├── train_ids.json      # Training IDs
│   │       └── train_labels.json   # Training labels
│   ├── ELAM/                       # ELAM dataset
│   │   ├── readme.md
│   │   ├── test/                   # Test set
│   │   │   ├── test_candidate.json # Candidate documents
│   │   │   ├── test_gt.trec        # Ground truth labels
│   │   │   ├── test_ids.json       # Test IDs
│   │   │   └── test_relative.json  # Relevant document relations
│   │   └── train/                  # Training set
│   │       ├── train_candidate.json # Candidate documents
│   │       ├── train_gt.trec        # Ground truth labels
│   │       ├── train_ids.json       # Training IDs
│   │       └── train_relative.json  # Relevant document relations
│   ├── LeCaRDv2/                   # LeCaRDv2 dataset
│   │   ├── test/                   # Test set
│   │   │   ├── test_candidate.json # Candidate documents
│   │   │   ├── test_gt.trec        # Ground truth labels
│   │   │   ├── test_ids.json       # Test IDs
│   │   │   └── test_query.json     # Query contents
│   │   └── train/                  # Training set
│   │       ├── train_candidate.json # Candidate documents
│   │       ├── train_gt.trec        # Ground truth labels
│   │       ├── train_ids.json       # Training IDs
│   │       └── train_query.json     # Query contents
│   └── README.md
└── figure/                         # Figures directory
    ├── fig2.png
    └── tab1.png
```

---
