ac_add_options --enable-optimize=-O2 # mozilla fallback
ac_add_options --enable-ipv6
ac_add_options --disable-debug
ac_add_options --disable-tests
ac_add_options --disable-updater
ac_add_options --disable-crashreporter
ac_add_options --disable-official-branding
ac_add_options --disable-accessibility
ac_add_options --enable-jemalloc
ac_add_options --enable-optimize
ac_add_options --with-branding=browser/branding/nightly
ac_add_options --host=x86_64-pc-mingw32 
ac_add_options --target=x86_64-pc-mingw32
ac_add_options --enable-application=browser
ac_add_options --enable-rust-simd
ac_add_options --enable-js-shell
ac_add_options --disable-warnings-as-errors
ac_add_options --disable-maintenance-service
mk_add_options MOZ_STYLO=1

ac_add_options --with-distribution-id=AnonymousID
ac_add_options --with-app-name=AnonymousName
ac_add_options --with-app-basename=AnonymousBaseName
ac_add_options --enable-verify-mar
ac_add_options --enable-update-channel=nightly
ac_add_options --enable-verify-mar 
ac_add_options --enable-rust-tests
ac_add_options --enable-dmd
ac_add_options --enable-extensions=default
ac_add_options --enable-eme=widevine

export MOZILLA_OFFICIAL=1
export BUILD_OFFICIAL=1

mk_add_options MOZILLA_OFFICIAL=1
mk_add_options BUILD_OFFICIAL=1

# Enable MOZ_ALLOW_LEGACY_EXTENSIONS
ac_add_options "MOZ_ALLOW_LEGACY_EXTENSIONS=1"

# Enable Telemetry
export MOZ_TELEMETRY_REPORTING=1

export BUILDING_RELEASE=1