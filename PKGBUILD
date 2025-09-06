pkgname=ruby-mustache
pkgver=1.1.1
pkgrel=1
pkgdesc="Mustache is a framework-agnostic way to render logic-free views"
arch=('x86_64')
url="https://github.com/defunkt/mustache"
license=('MIT')
depends=('ruby')
options=('!emptydirs')
source=(https://github.com/mustache/mustache/archive/refs/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz
    https://github.com/mustache/mustache/commit/407c6a5db6c1f1cfb40bd6113f07f067d07885a4.patch)
sha256sums=(9ab4a9842a37d5278789ba26152b0b78f649e3020266809ec33610a89f7e65ea
    e9405f47702596d2da8342fe9d27338996ecb59dfe3357f3a5f9a1305846633c)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    # update gemspec/Gemfile to allow newer version of the dependencies
    sed --in-place --regexp-extended \
        --expression 's|~>|>=|g' \
        "${pkgname#*-}.gemspec"

    patch --verbose --strip=1 --input="${srcdir}/407c6a5db6c1f1cfb40bd6113f07f067d07885a4.patch"

    sed --in-place --regexp-extended \
        --expression '/group :test do/,/end/d' \
        --expression '/SimpleCov.start do/,/end/d' \
        --expression '/simplecov/d' \
        Gemfile \
        test/helper.rb
}

build() {
    cd ${pkgname#*-}-${pkgver}

    local _gemdir="$(gem env gemdir)"

    gem build --verbose "${pkgname#*-}.gemspec"

    gem install \
        --local \
        --verbose \
        --ignore-dependencies \
        --no-user-install \
        --install-dir "tmp_install${_gemdir}" \
        --bindir "tmp_install/usr/bin" \
        "${pkgname#*-}-${pkgver}.gem"

    # remove unreproducible files
    rm --force --recursive --verbose \
        "tmp_install${_gemdir}/cache/" \
        "tmp_install${_gemdir}/gems/${pkgname#*-}-${pkgver}/vendor/" \
        "tmp_install${_gemdir}/doc/${pkgname#*-}-${pkgver}/ri/ext/"

    find "tmp_install${_gemdir}/gems/" \
        -type f \
        \( \
        -iname "*.o" -o \
        -iname "*.c" -o \
        -iname "*.so" -o \
        -iname "*.time" -o \
        -iname "gem.build_complete" -o \
        -iname "Makefile" \
        \) \
        -delete

    find "tmp_install${_gemdir}/extensions/" \
        -type f \
        \( \
        -iname "mkmf.log" -o \
        -iname "gem_make.out" \
        \) \
        -delete
}

package() {
    cd ${pkgname#*-}-${pkgver}

    cp --archive --verbose tmp_install/* ${pkgdir}
}

