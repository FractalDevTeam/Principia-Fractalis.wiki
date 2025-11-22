
## 📋 Prerequisites

### System Requirements
- **OS**: Linux, macOS, or Windows (WSL)
- **RAM**: 8GB minimum, 16GB recommended
- **Disk**: ~5GB for Lean + Mathlib + Principia Fractalis
- **Time**: First build takes 10-30 minutes

### Required Software
- **Lean 4**: Latest stable version (via elan)
- **Lake**: Lean's package manager (included with Lean)
- **Git**: For cloning the repository
- **PDFLaTeX**: Optional, for building the book from source

---

## 🚀 Quick Start (3 Steps)

### Step 1: Install Lean 4

```bash
# Install elan (Lean version manager)
curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh

# Restart your shell or run:
source ~/.elan/env

# Verify installation
lean --version
# Expected output: Lean (version 4.x.x, ...)
```

### Step 2: Clone the Repository

```bash
# Clone from GitHub
git clone https://github.com/FractalDevTeam/Principia-Fractalis.git

# Navigate to the repository
cd Principia-Fractalis
```

### Step 3: Build and Verify

```bash
# Navigate to Lean source code
cd 2_LEAN_SOURCE_CODE

# Update dependencies (first time only)
lake update

# Build all proofs
lake build PF
```

**Expected output:**
```
✔ [2293/2293] Built Main
Build completed successfully (2293 jobs).
```

---

## 📚 What to Read First

### For Quick Overview
1. Start with `README_START_HERE.md` in the root directory
2. Read the main `README.md` for repository structure
3. Browse `3_GITHUB_REPOSITORY/QUICK_START_GUIDE.md`

### For the Complete Book
- Download `Principia_Fractalis_v4.0_PUBLICATION_READY.pdf` (1,084 pages)
- Or view `Principia_Fractalis_Github-links.pdf` for version with hyperlinks

### For Specific Topics
- **P ≠ NP Proof**: See [[P vs NP Proof]] wiki page
- **Riemann Hypothesis**: See [[Riemann Hypothesis]] wiki page
- **Consciousness Theory**: See [[Consciousness Threshold]] wiki page
- **Lean Formalization**: See [[Lean Formalization Guide]] wiki page

---

## 🔍 Verifying Core Theorems

### Check P ≠ NP Proof

```bash
cd 2_LEAN_SOURCE_CODE

# Verify main P≠NP theorem
lake env lean PF/P_NP_Equivalence.lean

# Expected: No errors, successful compilation
```

### Check Spectral Gap Calculation

```bash
# Verify spectral gap Δ > 0
lake env lean PF/SpectralGap.lean
```

### Check Consciousness Threshold

```bash
# Verify ch₂ = 0.95 proof
lake env lean PF/ChernWeil.lean
```

### Verify Zero Sorries

```bash
# Search for any unproven statements
find PF -name "*.lean" -exec grep -H "sorry" {} \;

# Expected: No output (zero sorries)
```

---

## 📁 Repository Structure Guide

### Main Directories

```
Principia_Fractalis/
│
├── 1_BOOK_LATEX_SOURCE/          # LaTeX source + compiled PDF
│   ├── main.pdf                  # 1,084-page book
│   ├── chapters/                 # 48 chapters
│   ├── appendices/               # 24 appendices
│   ├── code/                     # Python verification scripts
│   └── figures/                  # Diagrams and plots
│
├── 2_LEAN_SOURCE_CODE/           # Lean 4 formalization
│   ├── PF/                       # Main proof modules
│   │   ├── P_NP_Equivalence.lean
│   │   ├── SpectralGap.lean
│   │   ├── ChernWeil.lean
│   │   └── [18 more files]
│   ├── lakefile.lean             # Build configuration
│   ├── lean-toolchain            # Lean version spec
│   └── lake-manifest.json        # Dependency manifest
│
├── 3_GITHUB_REPOSITORY/          # Documentation & guides
│   ├── QUICK_START_GUIDE.md
│   ├── NAVIGATION_MAP.md
│   └── COMPLETE_STATUS_REPORT.md
│
├── 4_P_NP_PROOF_VERIFICATION/    # Complete verification package
│   ├── README_START_HERE.md
│   ├── FINAL_VERIFICATION_REPORT.md
│   ├── PF/                       # Lean source copy
│   ├── DOCUMENTATION/            # Agent-generated docs
│   └── BUILD_LOGS/               # Compilation history
│
├── CHAPTER_XX_LEAN_STATUS.md     # Per-chapter status tables
├── CHAPTER_XX_REPORT.md          # Chapter implementation reports
├── AXIOMS_OVERVIEW.md            # Framework axioms
├── MASTER_REPORT.md              # Global summary (540KB)
└── SORRY_REPORT.md               # Zero-sorry certification
```

### Key Files to Explore

| File | Description |
|------|-------------|
| `MASTER_REPORT.md` | Comprehensive 540KB overview of all formalization |
| `AXIOMS_OVERVIEW.md` | Documentation of 3 framework axioms |
| `SORRY_REPORT.md` | Verification that all core proofs are complete |
| `CROSSMAP.md` | LaTeX ↔ Lean cross-reference index |
| `LEAN_INDEX.md` | Index of all Lean files |
| `LATEX_INDEX.md` | Index of LaTeX chapters/appendices |

---

## 🛠️ Building the Book from Source

### Prerequisites
```bash
# Install LaTeX (if not already installed)
sudo apt-get install texlive-full  # Ubuntu/Debian
# or
brew install --cask mactex          # macOS
```

### Build Steps
```bash
cd 1_BOOK_LATEX_SOURCE

# Compile (run multiple times for references)
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex

# Output: main.pdf (1,084 pages)
```

---

## 🧪 Running Verification Scripts

### Python Numerical Verification
```bash
cd 1_BOOK_LATEX_SOURCE/code

# Run spectral gap verification
python verify_spectral_gap.py

# Run Riemann hypothesis eigenvalue-zero verification
python verify_riemann_correspondence.py

# Run consciousness threshold validation
python verify_consciousness_threshold.py
```

---

## 📊 Checking Build Status

### Compilation Statistics
```bash
cd 2_LEAN_SOURCE_CODE

# Build with verbose output
lake build PF -v

# Check for errors
echo $?
# Expected: 0 (success)
```

### File-by-File Verification
```bash
# Verify each core file individually
for file in PF/*.lean; do
  echo "Checking $file..."
  lake env lean "$file"
done
```

---

## 🔬 For Researchers: Verification Workflow

### 1. Read Documentation
```bash
# Start with verification report
cat 4_P_NP_PROOF_VERIFICATION/README_START_HERE.md

# Review axiom justifications
cat AXIOMS_OVERVIEW.md

# Check master status
head -n 100 MASTER_REPORT.md
```

### 2. Verify Build
```bash
cd 2_LEAN_SOURCE_CODE
lake clean
lake update
lake build PF
```

### 3. Check Specific Theorems
```bash
# P≠NP main theorem
grep -A 20 "P_neq_NP_via_spectral_gap" PF/P_NP_Equivalence.lean

# Spectral gap positivity
grep -A 10 "spectral_gap_positive" PF/SpectralGap.lean

# Consciousness threshold
grep -A 10 "consciousness_threshold" PF/ChernWeil.lean
```

### 4. Cross-Reference with Book
```bash
# Open PDF
xdg-open Principia_Fractalis_v4.0_PUBLICATION_READY.pdf

# Compare with Lean formalization
# Use CHAPTER_XX_LEAN_STATUS.md files for mapping
```

---

## 🆘 Troubleshooting

### Build Fails
```bash
# Clean and rebuild
lake clean
lake update
lake build PF

# If still fails, check Lean version
lean --version
# Should be 4.x (specified in lean-toolchain)
```

### Missing Dependencies
```bash
# Update Mathlib and other dependencies
lake update

# Download pre-built Mathlib binaries (faster)
lake exe cache get
```

### Out of Memory
```bash
# Build single files to reduce memory usage
lake build PF/P_NP_Equivalence
lake build PF/SpectralGap
# etc.
```

### Permission Errors (Linux/macOS)
```bash
# Make elan accessible
chmod +x ~/.elan/bin/elan
chmod +x ~/.elan/bin/lean
chmod +x ~/.elan/bin/lake
```

---

## 📖 Next Steps

### After Successful Build

1. **Explore Core Theorems**: See [[Core Theorems]] for detailed theorem list
2. **Understand P≠NP Proof**: Read [[P vs NP Proof]] for step-by-step walkthrough
3. **Check Riemann Connection**: See [[Riemann Hypothesis]] for 150-digit verification
4. **Learn Lean Tactics**: Review [[Lean Formalization Guide]] for proof strategies
5. **Read the Book**: Study the complete 1,084-page textbook

### For Contributors

1. Read `CONTRIBUTING.md` (if available)
2. Open an issue on GitHub for questions
3. Submit pull requests for improvements
4. Help with documentation and educational materials

---

## 🎯 Learning Path by Background

### For Mathematicians
1. Start with book PDF (chapters 1-5 for foundations)
2. Review `CHAPTER_XX_LEAN_STATUS.md` for LaTeX↔Lean mapping
3. Study specific proof files in `PF/`
4. Verify theorems in your area of expertise

### For Computer Scientists
1. Focus on P≠NP proof chapters (book chapters 7-9, 21)
2. Review `PF/P_NP_Equivalence.lean` and `PF/TuringEncoding.lean`
3. Check computational complexity formalization
4. Verify spectral gap calculations

### For Lean Developers
1. Explore `PF/` directory structure
2. Review `lakefile.lean` for dependencies
3. Study proof tactics and strategies used
4. Check integration with Mathlib

### For Physicists/Neuroscientists
1. Read consciousness chapters (book chapter 6)
2. Review `PF/ChernWeil.lean` formalization
3. Check experimental validation data
4. Verify clinical accuracy claims

---

## ✅ Verification Checklist

- [ ] Lean 4 installed and working
- [ ] Repository cloned successfully
- [ ] Dependencies updated (`lake update`)
- [ ] Build successful (2293/2293 jobs)
- [ ] Zero sorries verified (grep search returns nothing)
- [ ] Main theorems compile without errors
- [ ] Book PDF downloaded and readable
- [ ] Documentation reviewed

**Once complete, you're ready to explore Principia Fractalis in depth!**

---

## 📧 Getting Help

- **GitHub Issues**: https://github.com/FractalDevTeam/Principia-Fractalis/issues
- **Email**: pablo@xluxx.net
- **Wiki**: Browse other wiki pages for detailed information

---

*For more detailed information on specific topics, see the other wiki pages linked throughout this guide.*
