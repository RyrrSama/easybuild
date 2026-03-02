# Advanced EasyConfig Concepts

## Complex Dependencies

### Direct Dependencies
Software that must be loaded when using your package:

```python
dependencies = [
    ('Python', '3.9.6'),
    ('FFTW', '3.3.9'),
    ('BLAS', '0.3.17'),
]
```

### Build Dependencies
Only needed during compilation:

```python
builddeps = [
    ('CMake', '3.20.1'),
    ('autotools', '20210101'),
    ('Perl', '5.32.0'),
]
```

### Conditional Dependencies
Dependencies that might vary by version:

```python
if version >= '2.0':
    dependencies.append(('Qt', '5.15.2'))
else:
    dependencies.append(('Qt', '4.8.7'))
```

## Easyblock Options

### Autotools/ConfigOpts Options

```python
easyblock = 'ConfigOpts'

# Pre-configure step
preconfigopts = 'export CUSTOM_VAR=value && '

# Configure command options
configopts = '--prefix=%(installdir)s --enable-shared --with-python=%(python)s'

# Make command modifications
buildopts = '-j %(parallel)s'  # Parallel build with auto-detected cores

# Make install options
installopts = 'DESTDIR=%(installdir)s'

# Post-install steps
postinstallcmds = [
    'chmod +x %(installdir)s/bin/*',
    'ln -s %(installdir)s/lib/libfoo.so.1 %(installdir)s/lib/libfoo.so',
]
```

### CMakeMake Options

```python
easyblock = 'CMakeMake'

# CMake configuration options
configopts = '-DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON'

# Specify source and build directories
srcdir = 'src'
builddirs = [('build', '')]

# CMAKE_PREFIX_PATH for finding dependencies
cmake_prefix_path = True  # Auto-set from dependencies
```

## Patches and Source Modifications

### Applying Patches

```python
patches = [
    'fix_build.patch',
    'security_fix.patch',
]

patch_level = 1  # Equivalent to patch -p1
```

### Embedding Patches

```python
patches = [
    ('fix_overflow.patch', 0),  # patch -p0
    ('compat.patch', 1),         # patch -p1
]
```

### Custom Unpacking

```python
sources = [{
    'url': 'https://example.com/%(name)s-%(version)s.zip',
    'extract_cmd': 'unzip -q %s',
}]

extract_sources = False  # Don't auto-extract if complex
unpack_sources = False
```

## Version Variables

Use these for dynamic version handling:

```python
# Access components of version
version = '3.9.6'

# Templates available:
# %(version_major)s = '3'
# %(version_minor)s = '9'
# %(version_micro)s = '6'
# %(version_major_minor)s = '3.9'

configopts = '--with-python=%(version_major_minor)s'
# Expands to: --with-python=3.9
```

## Environment Modifications

### Setting Environment Variables

```python
modextravars = {
    'PYTHONPATH': '%(installdir)s/lib/python%(version_major_minor)s/site-packages',
    'LD_LIBRARY_PATH': '%(installdir)s/lib:$LD_LIBRARY_PATH',
}
```

### Setting Aliases

```python
modsharedvars = {
    'PATH': '%(installdir)s/bin',
}
```

### Module Aliases

```python
modaliases = {
    'python3': 'Python/3.9.6-GCCcore-11.2.0',
}
```

## Extensions (Sub-packages)

Install Python packages or R packages as part of the build:

```python
exts_defaultclass = 'PythonPackage'
exts_default_options = {
    'source_urls': [PYPI_SOURCE],
    'use_pip': True,
}

exts_list = [
    ('numpy', '1.19.5', {}),
    ('scipy', '1.5.4', {}),
    ('matplotlib', '3.3.4', {}),
]
```

## Hooks & Callbacks

Run code at specific build stages:

```python
def pre_configure_step(self):
    """Custom setup before configuring"""
    self.log.info("Custom pre-configure step")
    # Custom logic here

def post_install_step(self):
    """Custom setup after installation"""
    # Verify installation
    run_cmd('%(installdir)s/bin/python --version')
```

## Error Handling

### Ignore Build Failures

```python
# Ignore non-critical build errors
ignore_ssl_verify = True

# Continue even if extensions fail
exts_list.append(('optional_package', '1.0', {'options': {'no_error': True}}))
```

### Custom Failure Messages

```python
postinstallcmds = [
    "test -f %(installdir)s/bin/executable || (echo 'Build verification failed' && false)",
]
```

## Toolchain-Specific Logic

```python
if TOOLCHAIN_NAME == 'GCCcore':
    configopts += ' --with-gcc'
elif TOOLCHAIN_NAME == 'intel':
    configopts += ' --with-icc'
```

## System Requirements

Specify minimum requirements:

```python
system_requirements = {
    'requires': ['libxml2-devel', 'libssl-devel'],  # yum/apt style
    'version': '11.0',
}
```

## Performance Tuning

### Parallel Build

```python
parallel = 4  # Use 4 cores for building

# Or dynamic based on system
import multiprocessing
max_parallel_build = multiprocessing.cpu_count()
```

### Optimization Flags

```python
configopts = '--enable-optimizations --with-lto'

# Or add to build options
buildopts = '-O3 -march=native'
```

## Example: Complex Package (HDF5)

```python
easyblock = 'ConfigOpts'

name = 'HDF5'
version = '1.12.0'
homepage = 'https://www.hdfgroup.org/HDF5/'
description = 'HDF5 data format'

toolchain = {'name': 'GCCcore', 'version': '11.2.0'}

sources = ['https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-%(version_major_minor)s/hdf5-%(version)s/src/hdf5-%(version)s.tar.gz']
checksums = ['6d4ce90bab5...']

builddeps = [
    ('CMake', '3.20.1'),
]

dependencies = [
    ('zlib', '1.2.11'),
]

preconfigopts = 'export CFLAGS="-O3 -march=native" && '

configopts = [
    '--enable-shared',
    '--enable-fortran',
    '--with-szlib=system',
    '--with-zlib=%%(installdir_zlib)s',
]

sanity_check_paths = {
    'files': ['bin/h5copy', 'lib/libhdf5.so'],
    'dirs': ['include'],
}

sanity_check_commands = [
    'h5dump --version',
]

modextravars = {
    'HDF5_DIR': '%(installdir)s',
}
```

## Next Steps

See `04_EXAMPLES/` for complete, working easyconfigs you can use and modify!
