pkgname=python-matplotlib
pkgver=3.10.6
pkgrel=1
_mpl_images_ver=3.10.3
_mpl_images_ftver=2.13.1
pkgdesc="A python plotting library, making publication quality plots"
arch=('x86_64')
url="https://matplotlib.org"
license=('PSF-2.0')
depends=(
    'gcc-libs'
    'glibc'
    'freetype2'
    'python'
    'python-contourpy'
    'python-cycler'
    'python-dateutil'
    'python-fonttools'
    'python-kiwisolver'
    'python-numpy'
    'python-packaging'
    'python-pillow'
    'python-pyparsing'
    'qhull'
)
makedepends=(
    'git'
    'python-meson-python'
    'python-pybind11'
    'python-build'
    'python-certifi'
    'python-installer'
    'python-setuptools-scm'
    'python-wheel'
)
source=(git+ssh://git@github.com/matplotlib/matplotlib.git#tag=v${pkgver}
        https://github.com/QuLogic/mpl-images/archive/v${_mpl_images_ver}-with-freetype-${_mpl_images_ftver}/mpl-images-${_mpl_images_ver}-with-freetype-${_mpl_images_ftver}.tar.gz
        freetype.patch)
sha256sums=(094a03efa058b633605d59128f06af25b2b33fd657c76a474dab42f6d6d474ef
    780a47ca5032dace4323475418b3573a953c8b75c351d3a00becdaf72dc626b6
    cbb3bd3ef8030c47454b97d0b63944f58636dd098f90146fe20b5172539c2154)

prepare() {
    cd ${pkgname#*-}

    # Allow to use new meson-python
    sed -i 's|,<0.17.0||' pyproject.toml

    # From Fedora/upstream
    patch -p1 < ${srcdir}/freetype.patch

    # Use appropriate baseline images for tests
    for _module in matplotlib mpl_toolkits
    do
        cp -r ${srcdir}/mpl-images-${_mpl_images_ver}-with-freetype-${_mpl_images_ftver}/lib/${_module}/* lib/${_module}
    done
}

build() {
    cd ${pkgname#*-}

    export SETUPTOOLS_SCM_PRETEND_VERSION=${pkgver}

    python3 -m build --wheel --no-isolation \
        -C setup-args=-Dsystem-freetype=true \
        -C setup-args=-Dsystem-qhull=true
}

package() {
    cd ${pkgname#*-}

    export SETUPTOOLS_SCM_PRETEND_VERSION=${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

    # Remove tests
    rm -r ${pkgdir}$(python3 -c "import site; print(site.getsitepackages()[0])")/{matplotlib,mpl_toolkits/*}/tests/
}
