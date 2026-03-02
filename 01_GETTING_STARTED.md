# EasyBuild Learning Guide

## What is EasyBuild?

EasyBuild is a Python-based framework for building, installing, and managing scientific software. It's widely used in High-Performance Computing (HPC) environments to automate the build and installation process of complex software packages.

### Key Benefits
- **Reproducibility**: Easyconfigs are version-controlled and easily reproducible
- **Automation**: Automates complex build procedures that might be error-prone manually
- **Consistency**: Ensures consistent builds across different systems
- **Community**: Large repository of pre-built easyconfigs for popular scientific software
- **Module Integration**: Integrates with module systems (Lmod, Environment Modules)

## Core Concepts

### 1. **Easyconfig Files (.eb)**
- Configuration files that describe how to build software
- Written in Python syntax
- Contains: software name, version, dependencies, build commands, etc.
- Example: `GCC-11.2.0.eb`, `Python-3.9.6.eb`

### 2. **Easyblocks**
- Python classes that implement build procedures for specific software
- Handle different build systems (CMake, Autotools, etc.)
- Can be generic or software-specific

### 3. **Toolchains**
- Predefined sets of compilers and tools
- Common toolchains: `GCCcore`, `intel`, `foss` (GCC + OpenBLAS + LAPACK + FFTW + ScaLAPACK)
- Example: `GCC/11.2.0` or `foss/2021b`

### 4. **Module Files**
- Generated automatically after building
- Used to set environment variables and load software
- Can be loaded with `module load packagename`

## Installation & Setup

### Method 1: Using pip (Easiest)
```bash
pip install --upgrade easybuild
```

### Method 2: From source
```bash
git clone https://github.com/easybuilders/easybuild.git
cd easybuild
python -m pip install -e .
```

## Basic Workflow

1. **Find or Create an Easyconfig**
   ```bash
   eb --search Python
   ```

2. **Build and Install**
   ```bash
   eb Python-3.9.6-GCCcore-11.2.0.eb
   ```

3. **Load the Module**
   ```bash
   module load Python/3.9.6-GCCcore-11.2.0
   ```

4. **Use the Software**
   ```bash
   python --version
   ```

## Directory Structure

```
/opt/software/          # Installation prefix
  └── Python/
      └── 3.9.6-GCCcore-11.2.0/
          ├── bin/
          ├── lib/
          └── ...

/opt/modules/           # Module files
  └── Python/
      └── 3.9.6-GCCcore-11.2.0
```

## Next Steps
1. See `02_EASYCONFIG_BASIC.md` for writing your first easyconfig
2. Check `03_EASYCONFIG_ADVANCED.md` for advanced concepts
3. Explore `04_EXAMPLES/` for practical examples
5. Review `05_BEST_PRACTICES.md` for production-ready configurations
