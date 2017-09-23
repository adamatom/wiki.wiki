# Vim Setup for Kernel Module Against Buildroot
Here are directions for setting up vim for doing development on an out of tree kernel module that will be built by buildroot.

## aarch64-gcc
During testing I wasn't able to point syntastic directly at the cross-compiling gcc binary. I needed to create a shell script indirection. It was handy for logging gcc flags at least:

        #!/bin/bash
        MYGCC=/home/adam/projects/idexx/acadia/buildroot/output/host/bin/aarch64-linux-gnu-gcc
        # Handy: echo "${MYGCC} $*" > /tmp/aarch64-gcc-debug
        $MYGCC $*

## Make tags
In the buildroot source directory for linux, generate tags file:

        ARCH=arm64 make tags

## Global .vimrc setup
* enable project specific .vimrc

        set exrc                            "Load .vimrc on a per-project basis
        set secure                          "prevent autocmd, shell, and write commands unless vimrc is owned by you

* Install the [Syntastic](https://github.com/vim-syntastic/syntastic) and [Completor](https://github.com/maralla/completor.vim) vim plugins.

* Configure syntastic

        let g:syntastic_always_populate_loc_list = 1
        let g:syntastic_auto_loc_list = 1
        let g:syntastic_check_on_open = 0
        let g:syntastic_check_on_wq = 0
        let g:syntastic_ignore_files = ['\m^/usr/include/']
        let g:syntastic_cpp_checkers = ['clang_check']
        let g:syntastic_c_checkers = ['gcc']
        let g:syntastic_c_compiler_options = ''
        let g:syntastic_c_no_default_include_dirs = 1
        let g:syntastic_rust_checkers = ['rustc']
        let g:syntastic_vim_checkers = ['vint']
* Configure completor

        function! IfExists(bin)
            return !empty(glob(a:bin)) ? a:bin : ''
        endfunction
        let g:completor_racer_binary = IfExists('/usr/bin/racer')
        let g:completer_python_binary = IfExists('/usr/bin/python3')
        let g:completer_node_binary = IfExists('/usr/bin/node')
        let g:completer_clang_binary = IfExists('/usr/bin/clang')
        let g:completer_go_binary = IfExists('/usr/bin/go')
        let g:completor_auto_close_doc = 0
        let g:completor_set_options = 0
        set completeopt+=menuone,preview

## Local .vimrc
Create a .vimrc in the root of your kernel module project. Include the tags file that built in your Linux kernel source in buildroot, and change the Syntastic C compiler to the indirection script:

        set tags=./tags,./TAGS,tags,TAGS,/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/tags
        let g:syntastic_c_compiler = 'aarch64-gcc'

## Project Makefile
Create a Makefile that allows you to cross compile your module against buildroot. It should look something like this:
## 
        BUILDROOT ?= ${PWD}/../buildroot
        KERNEL_VERSION ?= linux-2017.2_video_ea
        ARCH ?= arm64
        CROSS_COMPILE := $(BUILDROOT)/output/host/bin/aarch64-linux-gnu-
        KERNEL_DIR ?= $(BUILDROOT)/output/build/$(KERNEL_VERSION)
        
        .PHONY: all modules modules_clean
        
        all: modules
        clean: modules_clean
        
        modules:
        	ARCH=$(ARCH) CROSS_COMPILE=$(CROSS_COMPILE) $(MAKE) -C $(KERNEL_DIR) M=$(CURDIR)
        
        modules_clean:
        	ARCH=$(ARCH) CROSS_COMPILE=$(CROSS_COMPILE) $(MAKE) -C $(KERNEL_DIR) M=$(CURDIR) clean

You also need a KBuild:
        obj-m  += your-module.o

## Create Project `.syntastic_c_config`
* Run `make V=1` to see what flags are being provided to gcc:

        /home/adam/projects/idexx/acadia/kernel_modules/../buildroot/output/host/bin/aarch64-linux-gnu-gcc -Wp,-MD,/home/adam/projects/idexx/acadia/kernel_modules/.acadia_event_queue.o.d  -nostdinc -isystem /home/adam/projects/idexx/acadia/buildroot/output/host/opt/ext-toolchain/bin/../lib/gcc/aarch64-linux-gnu/6.3.1/include -I./arch/arm64/include -I./arch/arm64/include/generated/uapi -I./arch/arm64/include/generated  -I./include -I./arch/arm64/include/uapi -I./include/uapi -I./include/generated/uapi -include ./include/linux/kconfig.h -D__KERNEL__ -mlittle-endian -Wall -Wundef -Wstrict-prototypes -Wno-trigraphs -fno-strict-aliasing -fno-common -Werror-implicit-function-declaration -Wno-format-security -std=gnu89 -fno-PIE -mgeneral-regs-only -DCONFIG_AS_LSE=1 -fno-asynchronous-unwind-tables -mpc-relative-literal-loads -fno-delete-null-pointer-checks -Wno-frame-address -O2 --param=allow-store-data-races=0 -Wframe-larger-than=2048 -fno-stack-protector -Wno-unused-but-set-variable -Wno-unused-const-variable -fno-omit-frame-pointer -fno-optimize-sibling-calls -fno-var-tracking-assignments -g -Wdeclaration-after-statement -Wno-pointer-sign -fno-strict-overflow -fconserve-stack -Werror=implicit-int -Werror=strict-prototypes -Werror=date-time -DCC_HAVE_ASM_GOTO  -DMODULE -mcmodel=large  -DKBUILD_BASENAME='"acadia_event_queue"'  -DKBUILD_MODNAME='"acadia_event_queue"' -c -o /home/adam/projects/idexx/acadia/kernel_modules/acadia_event_queue.o /home/adam/projects/idexx/acadia/kernel_modules/acadia_event_queue.c

* Copy everything starting at -nostdinc up before -c. These are the required flags.

        -nostdinc -isystem /home/adam/projects/idexx/acadia/buildroot/output/host/opt/ext-toolchain/bin/../lib/gcc/aarch64-linux-gnu/6.3.1/include -I./arch/arm64/include -I./arch/arm64/include/generated/uapi -I./arch/arm64/include/generated  -I./include -I./arch/arm64/include/uapi -I./include/uapi -I./include/generated/uapi -include ./include/linux/kconfig.h -D__KERNEL__ -mlittle-endian -Wall -Wundef -Wstrict-prototypes -Wno-trigraphs -fno-strict-aliasing -fno-common -Werror-implicit-function-declaration -Wno-format-security -std=gnu89 -fno-PIE -mgeneral-regs-only -DCONFIG_AS_LSE=1 -fno-asynchronous-unwind-tables -mpc-relative-literal-loads -fno-delete-null-pointer-checks -Wno-frame-address -O2 --param=allow-store-data-races=0 -Wframe-larger-than=2048 -fno-stack-protector -Wno-unused-but-set-variable -Wno-unused-const-variable -fno-omit-frame-pointer -fno-optimize-sibling-calls -fno-var-tracking-assignments -g -Wdeclaration-after-statement -Wno-pointer-sign -fno-strict-overflow -fconserve-stack -Werror=implicit-int -Werror=strict-prototypes -Werror=date-time -DCC_HAVE_ASM_GOTO  -DMODULE -mcmodel=large  -DKBUILD_BASENAME='"acadia_event_queue"'  -DKBUILD_MODNAME='"acadia_event_queue"'

* Break up each flag onto a new line, replace all relative paths with absolute paths, remove all quotes and double quotes, save as `.syntastic_c_config`:

        -nostdinc
        -isystem /home/adam/projects/idexx/acadia/buildroot/output/host/opt/ext-toolchain/bin/../lib/gcc/aarch64-linux-gnu/6.3.1/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/generated/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/generated
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/generated/uapi
        -include /home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/linux/kconfig.h
        -D__KERNEL__
        -mlittle-endian
        -Wall
        -Wundef
        -Wstrict-prototypes
        -Wno-trigraphs
        -fno-strict-aliasing
        -fno-common
        -Werror-implicit-function-declaration
        -Wno-format-security
        -std=gnu89
        -fno-PIE
        -mgeneral-regs-only
        -DCONFIG_AS_LSE=1
        -fno-asynchronous-unwind-tables
        -mpc-relative-literal-loads
        -fno-delete-null-pointer-checks
        -Wno-frame-address
        -O2
        --param=allow-store-data-races=0
        -Wframe-larger-than=2048
        -fno-stack-protector
        -Wno-unused-but-set-variable
        -Wno-unused-const-variable
        -fno-omit-frame-pointer
        -fno-optimize-sibling-calls
        -fno-var-tracking-assignments
        -g
        -Wdeclaration-after-statement
        -Wno-pointer-sign
        -fno-strict-overflow
        -fconserve-stack
        -Werror=implicit-int
        -Werror=strict-prototypes
        -Werror=date-time
        -DCC_HAVE_ASM_GOTO
        -DMODULE
        -mcmodel=large
        -DKBUILD_BASENAME=acadia_event_queue
        -DKBUILD_MODNAME=acadia_event_queue

## Create Project `.clang_complete`
* Copy all include and std flags from `.syntastic_c_config` and paste into `.clang_complete`

        -nostdinc
        -isystem /home/adam/projects/idexx/acadia/buildroot/output/host/opt/ext-toolchain/bin/../lib/gcc/aarch64-linux-gnu/6.3.1/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/generated/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/generated
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/arch/arm64/include/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/uapi
        -I/home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/generated/uapi
        -include /home/adam/projects/idexx/acadia/buildroot/output/build/linux-2017.2_video_ea/include/linux/kconfig.h
        -std=gnu89


## Enjoy
Now syntastic shouldn't complain about Linux headers, and it will complain about problems with your source code. Completor should autocomplete Linux functions, and :tag, :tselect, and :tjump bindings should work on Linux kernel tags.