pkgname=perl-error
pkgver=0.17030
pkgrel=1
pkgdesc="Perl/CPAN Error module - Error/exception handling in an OO-ish way"
arch=('x86_64')
url="https://search.cpan.org/dist/Error/"
license=('Artistic-1.0-Perl')
depends=('perl')
options=('!emptydirs')
source=(https://cpan.metacpan.org/authors/id/S/SH/SHLOMIF/Error-${pkgver}.tar.gz)
sha256sums=(34d382276c0fb0d6b38355b94c96a30b12d834d5662eb53f088ee25e3e712924)

build() {
    cd Error-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd Error-${pkgver}

    make DESTDIR=${pkgdir} install
}
