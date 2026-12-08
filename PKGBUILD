# Maintainer: Shadichy <shadichy@blisslabs.org>
#
# ==============================================================================
# ChromiumOS-on-Arch PKGBUILD Hygiene Rules
# ==============================================================================
# 1. ZERO HARDCODED PATHS: authentic upstream URLs in source=(); optional local
#    source override via ${CROS_LOCAL_SRC:-}.
# 2. STRICT UNIFIED .patch POLICY: all source modifications are discrete unified
#    .patch files in source=()/sha256sums=(), applied in prepare() with patch -Np1.
# 3. DETERMINISTIC package(): NO `if` blocks, NO `|| true`; explicit installs only.
# 4. PORTABLE depends/makedepends: no chromium-clang-bin.
# 5. SKIP ARCH-EXISTING PACKAGES.
# 6. UTF-8 BUILD HYGIENE where applicable.
# 7. GIT & ZERO-BLOB HYGIENE.
# ==============================================================================

pkgname=cros-ocr
pkgver=0.1.0
pkgrel=1
pkgdesc='ChromiumOS Optical Character Recognition (OCR) service'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/ocr'
license=('BSD-3-Clause')
depends=('tesseract' 'leptonica' 'cros-libchrome' 'cros-libbrillo' 'cros-mojo-service-manager')
makedepends=('cros-common-mk' 'clang' 'compiler-rt' 'git' 'gn' 'lld' 'llvm' 'ninja' 'pkgconf' 'python' 'cros-dbus-client-headers' 'cros-protofiles' )
source=(
  "git+https://chromium.googlesource.com/chromiumos/platform2.git"
  '0001-arch-portability.patch'
  'ocr_service.service'
  'org.chromium.OpticalCharacterRecognition.service'
  'LICENSE'
)
sha256sums=(
  'SKIP'
  '8727ea4e097bc3d35e94e31136cc786c42165ba0b5b398e6fdc9d733155d75a8'
  'fc2a9cd4ee9adaf41e03d8650b983941707f336f86a013188268204b997632d9'
  'a55a6f8e6c3d0661248bc20270aa749627975c2d08bb11b0b3f56e8ae53b0f38'
  '7ef3c0ab4f55e5f7b5b30083be4ae2b341726e19dd693ec5ba093c24a93b005d'
)

_src_root() {
  if [[ -n "${CROS_LOCAL_SRC:-}" && -d "${CROS_LOCAL_SRC}/tree/src/platform2" ]]; then
    printf '%s\n' "${CROS_LOCAL_SRC}/tree/src/platform2"
  elif [[ -n "${CROS_LOCAL_SRC:-}" && -d "${CROS_LOCAL_SRC}/src/platform2" ]]; then
    printf '%s\n' "${CROS_LOCAL_SRC}/src/platform2"
  elif [[ -n "${CROS_LOCAL_SRC:-}" && -d "${CROS_LOCAL_SRC}/platform2/ocr" ]]; then
    printf '%s\n' "${CROS_LOCAL_SRC}/platform2"
  else
    printf '%s\n' "${srcdir}/platform2"
  fi
}

prepare() {
  local src_dir
  src_dir="$(_src_root)"
  rm -rf "${srcdir}/work"
  cp -a "${src_dir}/${pkgname#cros-}" "${srcdir}/work"
  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-arch-portability.patch"
}

build() {
  # Build images can ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious for our builds.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  platform2-arch-build --pkg ocr --src "${srcdir}/work" --out "${srcdir}/out"
}

package() {
  install -Dm755 "${srcdir}/out/out/Default/lib/libocr.so" \
    "${pkgdir}/usr/lib/libocr.so"
  install -Dm755 "${srcdir}/out/out/Default/ocr_service" \
    "${pkgdir}/usr/bin/ocr_service"
  install -Dm755 "${srcdir}/out/out/Default/ocr_tool" \
    "${pkgdir}/usr/bin/ocr_tool"
  install -dm755 "${pkgdir}/usr/include/ocr/mojo"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-data-view.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-data-view.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-features.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-features.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-forward.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-forward.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-import-headers.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-import-headers.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-params-data.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-params-data.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-shared.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-shared.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-shared-internal.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-shared-internal.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-shared-message-ids.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-shared-message-ids.h"
  install -Dm644 "${srcdir}/out/out/Default/gen/include/ocr/mojo/ocr_service.mojom-test-utils.h" \
    "${pkgdir}/usr/include/ocr/mojo/ocr_service.mojom-test-utils.h"
  install -Dm644 "${srcdir}/ocr_service.service" \
    "${pkgdir}/usr/lib/systemd/system/ocr_service.service"
  install -Dm644 "${srcdir}/work/dbus_permissions/org.chromium.OpticalCharacterRecognition.conf" \
    "${pkgdir}/etc/dbus-1/system.d/org.chromium.OpticalCharacterRecognition.conf"
  install -Dm644 "${srcdir}/org.chromium.OpticalCharacterRecognition.service" \
    "${pkgdir}/usr/share/dbus-1/system-services/org.chromium.OpticalCharacterRecognition.service"
  install -Dm644 "${srcdir}/work/minijail/ocr.conf" \
    "${pkgdir}/usr/share/minijail/ocr.conf"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
