
load("@module_versions//:versions.bzl", "YOLOD_VERSION")

# TODO(bd) convert these into template substitutions on config.h.in?

_MOLD_VERSION = '"{}"'.format(YOLOD_VERSION)
_MOLD_GIT_HASH = '\\"17956fdfa1ea18171587d02a7439e7dab6732ea1\\"'

print("MOLD_VERSION is [{}]".format(_MOLD_VERSION))

_BUILD_DEFINES = [
    "HAVE_MADVISE",
    "HAVE_UNAME",
    "HAVE_TARGET_X86_64=1",
    "HAVE_TARGET_I386=0",
    "HAVE_TARGET_ARM64LE=0",
    "HAVE_TARGET_ARM64BE=0",
    "HAVE_TARGET_ARM32LE=0",
    "HAVE_TARGET_ARM32BE=0",
    "HAVE_TARGET_RV32LE=0",
    "HAVE_TARGET_RV32BE=0",
    "HAVE_TARGET_RV64LE=0",
    "HAVE_TARGET_RV64BE=0",
    "HAVE_TARGET_PPC32=0",
    "HAVE_TARGET_PPC64V1=0",
    "HAVE_TARGET_PPC64V2=0",
    "HAVE_TARGET_S390X=0",
    "HAVE_TARGET_SPARC64=0",
    "HAVE_TARGET_M68K=0",
    "HAVE_TARGET_SH4LE=0",
    "HAVE_TARGET_SH4BE=0",
    "HAVE_TARGET_LOONGARCH32=0",
    "HAVE_TARGET_LOONGARCH64=0",
    "MOLD_X86_64=1",
    'MOLD_TARGET="X86_64"',
    "MOLD_FIRST_TARGET=X86_64",
    'MOLD_VERSION=\\"{}\\"'.format(YOLOD_VERSION),
    'MOLD_LIBDIR=\\".\\"', # TODO(bd) does this matter?
]

# TODO(bd) generate code in config.h?
genrule(
    name = "config_h",
    outs = ["config.h"],
    cmd = "touch $@",
)

# TODO(bd) extract the hash value from the .git directory using the
# following command:
#
#  cat ".git/$(cat .git/HEAD | sed 's/^ref: //')"
genrule(
    name = "mold_git_hash_h",
    outs = ["mold-git-hash.h"],
    cmd = 'echo "#define MOLD_GIT_HASH {}" > $@'.format(_MOLD_GIT_HASH),
)

cc_library(
    name = "lib",
    visibility = ["//visibility:private"],
    hdrs = [
        ":config_h",
        "lib/bitvector.h",
        "lib/integers.h",
        "lib/lib.h",
        "lib/atomics.h",
        "lib/siphash.h",
        "mold_git_hash_h",
    ],
    srcs = [
        "lib/perf.cc",
        "lib/compress.cc",
        "lib/demangle.cc",
        "lib/tar.cc",
        "lib/random.cc",
        "lib/aho-corasick.cc",
        "lib/glob.cc",
        "lib/hyperloglog.cc",
        "lib/crc32.cc",
        "lib/filepath.cc",
    ],
    defines = _BUILD_DEFINES,
    deps = [
        # TODO(bd) use thread building blocks from central registry
        # instead of local third-party directory?
        #
        # "@onetbb//:tbb",
        "//third-party/tbb:tbb",

        "@xxhash",
        "@zlib",
        "@zstd",
    ],
)

cc_binary(
    name = "yolod",
    visibility = ["//visibility:public"],
    srcs = [
        "src/archive-file.cc",
        "src/cmdline.cc",
        "src/elf.cc",
        "src/elf.h",
        "src/entry.cc",
        "src/error.cc",
        "src/filetype.cc",
        "src/gc-sections.cc",
        "src/gdb-index.cc",
        "src/icf.cc",
        "src/input-files.cc",
        "src/input-sections.cc",
        "src/jobs-unix.cc",
        "src/linker-script.cc",
        "src/lto.h",
        "src/lto-unix.cc",
        "src/main.cc",
        "src/mapfile.cc",
        "src/mapped-file-unix.cc",
        "src/mold.h",
        "src/mold-wrapper.c",
        "src/output-chunks.cc",
        "src/output-file-unix.cc",
        "src/passes.cc",
        "src/relocatable.cc",
        "src/shrink-sections.cc",
        "src/signal-unix.cc",
        "src/subprocess-unix.cc",
        "src/thunks.cc",
        "src/tls.cc",
        # architecture
        "src/arch-x86-64.cc",
    ],
    defines = _BUILD_DEFINES,
    deps = [
        "@blake3",
        ":lib",
    ],
)

# other architectures
#
# src/arch-arm32.cc
# src/arch-arm64.cc
# src/arch-i386.cc
# src/arch-loongarch.cc
# src/arch-m68k.cc
# src/arch-ppc32.cc
# src/arch-ppc64v1.cc
# src/arch-ppc64v2.cc
# src/arch-riscv.cc
# src/arch-s390x.cc
# src/arch-sh4.cc
# src/arch-sparc64.cc

# unsupported operating system
#
# src/jobs-win32.cc
# src/lto-win32.cc
# src/mapped-file-win32.cc
# src/output-file-win32.cc
# src/signal-win32.cc
# src/subprocess-win32.cc
