pkgname=libassuan
pkgver=3.0.2
pkgrel=1
pkgdesc="IPC library used by some GnuPG related software"
arch=('x86_64')
url="https://www.gnupg.org/related_software/libassuan/"
license=(
    'FSFULLR'
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'bash'
    'glibc'
    'libgpg-error'
)
source=(https://www.gnupg.org/ftp/gcrypt/${pkgname}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(d2931cdad266e633510f9970e1a2f346055e351bb19f9b78912475b8074c36f6)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make -C doc html
    makeinfo --html --no-split -o doc/assuan_nochunks.html doc/assuan.texi
    makeinfo --plaintext       -o doc/assuan.txt           doc/assuan.texi
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -v -dm755   ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/html
    install -v -m644 doc/assuan.html/* ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/html
    install -v -m644 doc/assuan_nochunks.html ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -v -m644 doc/assuan.{txt,texi} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
