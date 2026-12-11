# Changelog

## [0.7.0](https://github.com/ternbusty/takoyaki/compare/v0.6.1...v0.7.0) (2026-12-07)


### 🎉 Features

* add bootstrap C constructor for two-stage namespace setup ([87bbd33](https://github.com/ternbusty/takoyaki/commit/87bbd33015ae68bec66ef9ca2996136f64161042))
* add capability, rlimit, setgroups, and close_range support ([c34d59d](https://github.com/ternbusty/takoyaki/commit/c34d59dbe855d43c6ded83b4fbc0a1a971ee9c04))
* add main and init process orchestration ([ae5c977](https://github.com/ternbusty/takoyaki/commit/ae5c9773d071aea656b908bed8611fceb0337589))
* add oci spec, container state, and runtime config ([7e465c3](https://github.com/ternbusty/takoyaki/commit/7e465c329f99df3da4b3c2778be2bfae9b40120b))
* add panama ffm wrappers for libc and bootstrap symbol ([5925cef](https://github.com/ternbusty/takoyaki/commit/5925cef225007974e72068ddb41a5b808716543f))
* add rootfs pivot, cgroup v2 setup, and namespace flag mapping ([63569d7](https://github.com/ternbusty/takoyaki/commit/63569d707b0025f548dbf2d03a6dc7092642d0c7))
* add runc-compatible cli with create/start/state/kill/delete ([6ab1ebc](https://github.com/ternbusty/takoyaki/commit/6ab1ebc854b20c22aa211ec5eca701f0bbb1a6c8))
* add seccomp filter via libseccomp ffm bindings ([18b11fb](https://github.com/ternbusty/takoyaki/commit/18b11fbba7512b1c175427c23ddca9b4eb6e7518))
* add structured logger and jackson json codec ([0a5f3f5](https://github.com/ternbusty/takoyaki/commit/0a5f3f52316696b58a598b7c2a5a8ba19006e9df))
* add unix socket notify and sync channel ipc ([527199c](https://github.com/ternbusty/takoyaki/commit/527199ccf316cda0fb6e77041b39a4b66eabb17b))
* **apparmor:** add profile staging via /proc/self/attr/exec ([327d992](https://github.com/ternbusty/takoyaki/commit/327d9921ebe7545dd4972b5403df2a39b471858b))
* **bootstrap:** use clone3 with pidfd, fall back to clone ([debc84a](https://github.com/ternbusty/takoyaki/commit/debc84af38c1fa5004623fd744230df46c12ab5f))
* **build:** build a fully static x86_64 binary with musl ([#106](https://github.com/ternbusty/takoyaki/issues/106)) ([5f0313f](https://github.com/ternbusty/takoyaki/commit/5f0313f324b0795291520480b4cc21e74ba282e5))
* **cgroup:** add applyLimitsOnly entry point for update command ([8f3bf2f](https://github.com/ternbusty/takoyaki/commit/8f3bf2f97bbef8fa7cfb5904f95ab989beccf50c))
* **cgroup:** emit bpf program for linux.resources.devices and attach ([dd4e17e](https://github.com/ternbusty/takoyaki/commit/dd4e17ec4ac7d309ad4afc63c0c2e73147e9e11b))
* **cgroup:** honour cpu.burst / cpu.idle, hugepageLimits and blockIO ([#39](https://github.com/ternbusty/takoyaki/issues/39)) ([2f6f8d1](https://github.com/ternbusty/takoyaki/commit/2f6f8d115f1544e8a7cdf0d10e3d8b3b149988d9))
* **cgroup:** parse and apply resources.unified, warn on realtime CPU ([#35](https://github.com/ternbusty/takoyaki/issues/35)) ([6713d0b](https://github.com/ternbusty/takoyaki/commit/6713d0bd699e164bac53bd4699a4dcd90d228de1))
* **cgroup:** write cpuset.cpus and cpuset.mems for cpu controller ([db1dd3f](https://github.com/ternbusty/takoyaki/commit/db1dd3f40145e8ee9aad3b73dbb99b39b56a7c01))
* **cli:** add events subcommand for resource stats stream ([c4655fa](https://github.com/ternbusty/takoyaki/commit/c4655fa9c29a3de0b736cb74f0b101edfdc026b0))
* **cli:** add exec subcommand via setns to join existing namespaces ([a9c81c0](https://github.com/ternbusty/takoyaki/commit/a9c81c0213a79b6fae1ce6aace8be87c6da9f9c3))
* **cli:** add list and ps subcommands ([a248ff6](https://github.com/ternbusty/takoyaki/commit/a248ff6de8bc42494a49bde8b9e8af070e6519fd))
* **cli:** add pause and resume via cgroup.freeze ([2a64834](https://github.com/ternbusty/takoyaki/commit/2a6483417d2cd7737b687e8b732a2f54674ea68e))
* **cli:** add update subcommand for runtime resource changes ([714647f](https://github.com/ternbusty/takoyaki/commit/714647f12e477a717d68925b16a4fb74841f6e88))
* **cli:** register new subcommands on TakoyakiRoot ([0d8e8d5](https://github.com/ternbusty/takoyaki/commit/0d8e8d55f6b8f5fd724fa96532eb56c6d15ef8ed))
* **console:** allocate pty and ship master fd via console-socket ([c76fdda](https://github.com/ternbusty/takoyaki/commit/c76fdda259effb4f3462dd4d28f57ee3603990c8))
* **hooks,kill:** make prestart hook failure abort create; parse kill signal first ([777afc8](https://github.com/ternbusty/takoyaki/commit/777afc817508c80bb2f7b33b5b1e96354b91320a))
* **hooks:** add lifecycle hook runner with stdin state pipe ([ea79a23](https://github.com/ternbusty/takoyaki/commit/ea79a239ccb8d8c23f817b4b5edf5a2f4d7e8688))
* **hooks:** integrate lifecycle hooks in main/start/delete ([a09cb8f](https://github.com/ternbusty/takoyaki/commit/a09cb8f95257c7eaf5eb241d775987687fe9bcd3))
* **init:** wire new hardening modules and switch to setres*/non-dumpable ([35d8246](https://github.com/ternbusty/takoyaki/commit/35d8246cd172ae251f9bbcafe8707ebbb483951a))
* **init:** wire selinux, keyring, timens offsets, and reflect-config additions ([2102152](https://github.com/ternbusty/takoyaki/commit/21021528f29c843e13b72ad15dd295bd484fd5d7))
* **ioloop:** replace platform threads with epoll IoLoop + virtual threads ([#84](https://github.com/ternbusty/takoyaki/issues/84)) ([4356c5e](https://github.com/ternbusty/takoyaki/commit/4356c5e93cbbf8fc256f25c3536eaf2b32176f8d))
* **ipc:** add SCM_RIGHTS sendmsg/recvmsg helper for fd passing ([ac31034](https://github.com/ternbusty/takoyaki/commit/ac3103426ae52eee12a8b406188dd886098dcdee))
* link libseccomp at NEEDED to drop explicit preload ([907e35e](https://github.com/ternbusty/takoyaki/commit/907e35e9b197fb1fbc6070a3e64dc914e8452d31))
* **namespace:** unshare cgroup and time namespaces in bootstrap ([868b29c](https://github.com/ternbusty/takoyaki/commit/868b29ca0575d3925e877145e4a4db58386b37d1))
* **network:** add loopback interface up via ioctl ([c7e6080](https://github.com/ternbusty/takoyaki/commit/c7e6080925f6e94ccff94b5982ae56bca04da60a))
* **oci:** pass more of opencontainers/runtime-tools validation suite ([d9b582c](https://github.com/ternbusty/takoyaki/commit/d9b582c4faad553fb2f657e0c796c1ab3d3522c2))
* **oci:** pass more validation tests — namespace path, rootfsPropagation, oom, rlimits ([da7807c](https://github.com/ternbusty/takoyaki/commit/da7807cd1e7b5b57d9b9b3c55f7a3088ae6c4f22))
* **rootfs:** add device creation via mknod with bind fallback ([c09ed80](https://github.com/ternbusty/takoyaki/commit/c09ed8028dceece4d3e8a8fd743cdbe08ca118d4))
* **rootfs:** add idmap mount primitive (open_tree + mount_setattr + move_mount) ([62c6941](https://github.com/ternbusty/takoyaki/commit/62c69417045596e2610cd7b1eb90801b7f715669))
* **rootfs:** auto-generate /etc/passwd and /etc/group entries ([74587a3](https://github.com/ternbusty/takoyaki/commit/74587a36b4b672561a4487511734104cd0510330))
* **rootfs:** default MS_NOSUID on rootfs bind ([89706b5](https://github.com/ternbusty/takoyaki/commit/89706b5e799441aeb6a3c7e6a2b41b81ce61215d))
* **rootfs:** mask sensitive paths and read-only remount paths ([4897162](https://github.com/ternbusty/takoyaki/commit/4897162315244a108845431d751deb3a2b07cfd3))
* **rootfs:** wire idmap mount via helper-spawned user namespace ([53ad779](https://github.com/ternbusty/takoyaki/commit/53ad7790c98f4958d9a3fc212a56cf49710441f1))
* **rootless:** use newuidmap/newgidmap helpers for multi-range maps ([b80af02](https://github.com/ternbusty/takoyaki/commit/b80af0217605591eedc76d039099cf4e64097198))
* **seccomp:** forward SCMP_ACT_NOTIFY fd to listenerPath via host-prepared socket ([cee91c1](https://github.com/ternbusty/takoyaki/commit/cee91c1f4af14395ed4666ecbf0dcdec57008973))
* **seccomp:** load conditionally on NNP to align with runc / youki ([#28](https://github.com/ternbusty/takoyaki/issues/28)) ([ee8d859](https://github.com/ternbusty/takoyaki/commit/ee8d859efdfdedc631aef134147c47092d9404fd))
* **seccomp:** support arg-conditional rules and report notify fd ([adea061](https://github.com/ternbusty/takoyaki/commit/adea06109c5423ae103fc691753f0a0931e97d66))
* **seccomp:** translate filter flags, reject NOTIFY-on-write, validate errno ([#36](https://github.com/ternbusty/takoyaki/issues/36)) ([195ded2](https://github.com/ternbusty/takoyaki/commit/195ded236a593b1ef6076ed1cf183eaa5f4dfc28))
* **security:** CVE-2019-5736 exe-seal mitigation ([#66](https://github.com/ternbusty/takoyaki/issues/66)) ([09b54b6](https://github.com/ternbusty/takoyaki/commit/09b54b6ddc69a616afb408398f9553e85f8a94d8))
* **security:** join new kernel session keyring per container ([3a9d185](https://github.com/ternbusty/takoyaki/commit/3a9d18597ccb9f947af357d89082c6eb9995a3ba))
* **selinux:** apply selinuxLabel via /proc/self/attr/exec ([0d25da5](https://github.com/ternbusty/takoyaki/commit/0d25da56eaeb8b620a2805c264b69bd6f52da12e))
* **selinux:** set keycreate label before session keyring join ([#68](https://github.com/ternbusty/takoyaki/issues/68)) ([cac159a](https://github.com/ternbusty/takoyaki/commit/cac159a1db6c1966ed7c17bd8fc2cec66c63a046))
* **spec:** add cpuset/timeOffsets/deviceCgroup/per-mount-propagation fields ([5736072](https://github.com/ternbusty/takoyaki/commit/57360727b7e808850f79a1ee1aff00e11fa88d29))
* **spec:** add hooks, annotations, sysctl, apparmor fields to oci spec ([72bd492](https://github.com/ternbusty/takoyaki/commit/72bd492d7bbc36c5a026f0972872d106b1d4ba9f))
* **syscall:** add setresuid/setresgid, mknod, ioctl wrappers ([be8ec32](https://github.com/ternbusty/takoyaki/commit/be8ec321f12048fa142e25e44632200723472f71))
* **sysctl:** add module to apply oci linux.sysctl to /proc/sys ([e8c248c](https://github.com/ternbusty/takoyaki/commit/e8c248c97d8e08a301bf0a7dafc2eb00a042002f))
* **test:** add runc bats integration test suite ([#63](https://github.com/ternbusty/takoyaki/issues/63)) ([e62e54c](https://github.com/ternbusty/takoyaki/commit/e62e54c873c7d6911ea083b946f5cfe9fc4059d0))
* **time-ns:** apply linux.timeOffsets to /proc/self/timens_offsets ([632de84](https://github.com/ternbusty/takoyaki/commit/632de8486fb7c4a94de3f8f85c011841368874c7))


### 🐛 Bug Fixes

* **apparmor:** drop securityfs presence check that always fails post-pivot ([458a967](https://github.com/ternbusty/takoyaki/commit/458a9677aaf772564d0a7d06b6b6f375e8a54548))
* **apparmor:** try /proc/self/attr/apparmor/exec before legacy attr/exec ([881d242](https://github.com/ternbusty/takoyaki/commit/881d242bd1c5265ad2388077382e973a572bb59a))
* **build:** import java.time.Duration in build.gradle.kts ([f3612d5](https://github.com/ternbusty/takoyaki/commit/f3612d53760282ef101726602760dc22bbb5c2ac))
* **capability:** warn on unknown cap names, pre-check ambient raise ([#37](https://github.com/ternbusty/takoyaki/issues/37)) ([02f8a22](https://github.com/ternbusty/takoyaki/commit/02f8a22c09bf53e05ac3eeaad3aec9dec8a41348))
* **cgroup:** retry rmdir until it succeeds; CI was still racing teardown ([0da7bcf](https://github.com/ternbusty/takoyaki/commit/0da7bcfcd0f01f6d3144111892900b8cae2eee61))
* **cgroup:** use cgroup.kill + procs poll to avoid rmdir EBUSY race ([a11d2cc](https://github.com/ternbusty/takoyaki/commit/a11d2cced9108d9fa811f82f4432e4be239e65da))
* **ci:** add jextract install step to release workflow ([#61](https://github.com/ternbusty/takoyaki/issues/61)) ([3944fe6](https://github.com/ternbusty/takoyaki/commit/3944fe61a062636c386e2b1797466e8134e0e0ad))
* **cli:** report the real runtime name and version in --version and help ([#77](https://github.com/ternbusty/takoyaki/issues/77)) ([4d66e03](https://github.com/ternbusty/takoyaki/commit/4d66e0329a4dada4061175a03de001194e6b87b3))
* **console:** stop blocking on the pty master from virtual threads ([#90](https://github.com/ternbusty/takoyaki/issues/90)) ([30319d7](https://github.com/ternbusty/takoyaki/commit/30319d7508175a64a998fd20b8bfa4a1a890c3d9))
* **create,start:** move process.args validation from create to start ([54e1f96](https://github.com/ternbusty/takoyaki/commit/54e1f9673937bf0941b83e4265eefa1897434b36))
* **create:** avoid SubstrateVM safepoint deadlock after fork ([#85](https://github.com/ternbusty/takoyaki/issues/85)) ([901a289](https://github.com/ternbusty/takoyaki/commit/901a28959c4402a4f0e73b426134ab341496e347))
* **create:** reap stage-1 after the init reports ready ([#107](https://github.com/ternbusty/takoyaki/issues/107)) ([711f239](https://github.com/ternbusty/takoyaki/commit/711f23954b3f602159923198ebce30989ffb741b))
* **devices,ci:** pre-pend OCI default device allows; flatten tarball; skip v1 cgroup tests ([dc11130](https://github.com/ternbusty/takoyaki/commit/dc1113032f70a33bfa7a900ef7ee1a1d235a5793))
* **examples:** add inheritable to busybox-sleep capability sets ([#48](https://github.com/ternbusty/takoyaki/issues/48)) ([cbec78a](https://github.com/ternbusty/takoyaki/commit/cbec78a6b8eb68bc5708388bc199c4f9316917b6))
* **exec:** apply the container's process restrictions instead of bare setns ([#46](https://github.com/ternbusty/takoyaki/issues/46)) ([70edfc4](https://github.com/ternbusty/takoyaki/commit/70edfc44fa6302c208f5d4459a5fd1206bb86247))
* **hooks:** always clear env before running a hook ([#34](https://github.com/ternbusty/takoyaki/issues/34)) ([bf9545b](https://github.com/ternbusty/takoyaki/commit/bf9545b62ddc839705576fd809791783be30ea0e))
* **hooks:** run createContainer and startContainer inside the init ([#31](https://github.com/ternbusty/takoyaki/issues/31)) ([8f9a172](https://github.com/ternbusty/takoyaki/commit/8f9a1720391ee6f19b19488a433d7cda5e477566))
* **idmap:** set up helper userns from main process, swap uid_map direction ([7ed1831](https://github.com/ternbusty/takoyaki/commit/7ed183198ca0db2417efee67f9dabcc8e4e0de85))
* **ioloop:** keep the virtual thread scheduler to one carrier at run time ([#87](https://github.com/ternbusty/takoyaki/issues/87)) ([d17a3eb](https://github.com/ternbusty/takoyaki/commit/d17a3eb6e7b270d3e8db1252c2e0a92d17cff1c2))
* **mount:** open_tree + move_mount for userns inaccessible bind sources ([#64](https://github.com/ternbusty/takoyaki/issues/64)) ([e1bc57d](https://github.com/ternbusty/takoyaki/commit/e1bc57d4b53d5082f5040edc297f5b89aac9f9c4))
* move IdmapHelper fork child to C to avoid SubstrateVM post-fork hang ([#69](https://github.com/ternbusty/takoyaki/issues/69)) ([031d37b](https://github.com/ternbusty/takoyaki/commit/031d37b700f174dda29ff10a191f8e0944a82ff7))
* **native-image:** register seccomp_rule_add_array foreign descriptor ([4cb86e5](https://github.com/ternbusty/takoyaki/commit/4cb86e5fd5b23e819818842da66674db5843183f))
* preserve MS_NOSUID across readonly remount; resolve bundle to absolute path ([e4253a5](https://github.com/ternbusty/takoyaki/commit/e4253a53fda9d262d572641f8adede07d0181d2e))
* **release:** ship the AppArmor profile and make install.sh fail on HTTP errors ([#117](https://github.com/ternbusty/takoyaki/issues/117)) ([b4dd023](https://github.com/ternbusty/takoyaki/commit/b4dd02325ef7d9571b813913d7086948dba58fa5))
* **rootfs:** add /dev/console to the default bind-mount set ([#40](https://github.com/ternbusty/takoyaki/issues/40)) ([10d159f](https://github.com/ternbusty/takoyaki/commit/10d159fa784ea5234565848c80f99125f928275b))
* **rootfs:** keep /dev/ptmx as pts/ptmx and remount a read-only /dev last ([#91](https://github.com/ternbusty/takoyaki/issues/91)) ([dd7eb37](https://github.com/ternbusty/takoyaki/commit/dd7eb379c9edd362f09f616c1ac39bf55a103c7f))
* **rootfs:** mount on opened mount points so a swapped-in symlink cannot move a mount out of the rootfs ([#118](https://github.com/ternbusty/takoyaki/issues/118)) ([1f6af22](https://github.com/ternbusty/takoyaki/commit/1f6af22985a2ba6bb59368bf4678fed207d682bc))
* **seccomp:** abort init when seccomp_load fails instead of silently continuing ([#33](https://github.com/ternbusty/takoyaki/issues/33)) ([bedf686](https://github.com/ternbusty/takoyaki/commit/bedf686c07d3ce590bafb74e4172379f3513832c))
* **start:** revert process.args validation; runtime-tools wants no error ([2bb9ae2](https://github.com/ternbusty/takoyaki/commit/2bb9ae2376d84560391a193d7923d3ed58f2d0f3))
* **sysctl:** reject non-namespaced keys before writing ([#27](https://github.com/ternbusty/takoyaki/issues/27)) ([12ab645](https://github.com/ternbusty/takoyaki/commit/12ab64507e3b0a8894325794583211d01861e05a))
* **tests:** scale bats timeout by test count, drop daily cron ([#65](https://github.com/ternbusty/takoyaki/issues/65)) ([b77b74b](https://github.com/ternbusty/takoyaki/commit/b77b74b1cfb0a5cb37c4ef043542f0665e368807))
* **timens,bind-ro:** apply timens offsets pre-exec; remount bind for access flags ([33df491](https://github.com/ternbusty/takoyaki/commit/33df49187414f90d272719d3f430bf9a129e3c29))
* **usermap:** only write setgroups=deny when writing gid_map directly ([#32](https://github.com/ternbusty/takoyaki/issues/32)) ([ebc2aef](https://github.com/ternbusty/takoyaki/commit/ebc2aef4e71186aa3dcf9b40d15c4aa3731f2f7b))


### ⚡ Performance Improvements

* add run subcommand that does create + start + wait + delete in one process ([#18](https://github.com/ternbusty/takoyaki/issues/18)) ([26e9638](https://github.com/ternbusty/takoyaki/commit/26e963894365153b624bcaee6c64ef81d78753f6))
* **build:** disable SecurityServicesFeature to trim unused crypto from binary ([#86](https://github.com/ternbusty/takoyaki/issues/86)) ([9d5cecb](https://github.com/ternbusty/takoyaki/commit/9d5cecb31e152a492cf16c8c04cbf64895efee46))
* cold start optimizations (-12 ms TOTAL, -34% --version) ([6842e0f](https://github.com/ternbusty/takoyaki/commit/6842e0fdba6246d11bf842dfc0739a1f3c4c647d))
* **create:** spawn stage-1 directly into the container cgroup ([#92](https://github.com/ternbusty/takoyaki/issues/92)) ([e97abeb](https://github.com/ternbusty/takoyaki/commit/e97abebcef76b164fe0d3d35eafc43653f150b50))
* **ffm:** call jextract bindings through constant downcall handles ([#88](https://github.com/ternbusty/takoyaki/issues/88)) ([fbc69f8](https://github.com/ternbusty/takoyaki/commit/fbc69f83a5ab133aa790fec2f6b3b5563463ad0d))
* **ffm:** call native functions through @CFunction ([#113](https://github.com/ternbusty/takoyaki/issues/113)) ([95ef0dd](https://github.com/ternbusty/takoyaki/commit/95ef0dd8288da2f65a25dee0658093d0694ce0ac))
* **ffm:** generate struct accessors with constant offsets ([#104](https://github.com/ternbusty/takoyaki/issues/104)) ([8f03b17](https://github.com/ternbusty/takoyaki/commit/8f03b1773d2d3c55380c4250f0e91d3da08b60f5))
* **ffm:** pass glibc's sockaddr unions through constant handles ([#109](https://github.com/ternbusty/takoyaki/issues/109)) ([66656de](https://github.com/ternbusty/takoyaki/commit/66656de80f602b29354c585fb55e02b64e9d08db))
* replace jackson-databind with a hand-rolled JSON codec ([#16](https://github.com/ternbusty/takoyaki/issues/16)) ([483f25a](https://github.com/ternbusty/takoyaki/commit/483f25aae1e13c0ab0c176036fd1c52ae27cd847))
* **seccomp:** switch to binary-tree matching once the rule set exceeds 32 ([#38](https://github.com/ternbusty/takoyaki/issues/38)) ([273dbb6](https://github.com/ternbusty/takoyaki/commit/273dbb6240cc8fa47679baef99de31967e1b17a2))
* trim glibc locale init and drop picocli ([#15](https://github.com/ternbusty/takoyaki/issues/15)) ([faa0af3](https://github.com/ternbusty/takoyaki/commit/faa0af36d7e3238607075337327c3375ac10612a))


### 🔗 Dependencies

* **deps:** bump com.fasterxml.jackson.datatype:jackson-datatype-jdk8 ([#10](https://github.com/ternbusty/takoyaki/issues/10)) ([9033ed2](https://github.com/ternbusty/takoyaki/commit/9033ed2436eb7700530e775d5bb325c63e24d933))
* **deps:** bump gradle-wrapper from 9.5.1 to 9.6.1 ([#25](https://github.com/ternbusty/takoyaki/issues/25)) ([35509c3](https://github.com/ternbusty/takoyaki/commit/35509c3e913a711c47f0c03114fcd41c6fa00642))
* **deps:** bump gradle-wrapper from 9.6.1 to 9.7.0 ([#58](https://github.com/ternbusty/takoyaki/issues/58)) ([6c588b9](https://github.com/ternbusty/takoyaki/commit/6c588b9013535ca4f5c4560ec14d48b3489a6afe))
* **deps:** bump gradle-wrapper from 9.7.0 to 9.7.1 ([#72](https://github.com/ternbusty/takoyaki/issues/72)) ([293e40f](https://github.com/ternbusty/takoyaki/commit/293e40f7465ff763dd3d156e2b4de09ca3f06637))
* **deps:** bump gradle-wrapper from 9.7.1 to 9.8.0 ([#98](https://github.com/ternbusty/takoyaki/issues/98)) ([c01a879](https://github.com/ternbusty/takoyaki/commit/c01a87928fd4dbd31d2afca62d47262430402d30))
* **deps:** bump gradle-wrapper from 9.8.0 to 9.8.1 ([#100](https://github.com/ternbusty/takoyaki/issues/100)) ([5807d0c](https://github.com/ternbusty/takoyaki/commit/5807d0c17cccfc76c2ac7b3a039b760617083cd2))
* **deps:** bump gradle-wrapper from 9.8.1 to 9.8.2 ([#102](https://github.com/ternbusty/takoyaki/issues/102)) ([5134f16](https://github.com/ternbusty/takoyaki/commit/5134f168b637af8e43063518478c361bba6b5adc))
* **deps:** bump gradle-wrapper from 9.8.2 to 9.9.1 ([#114](https://github.com/ternbusty/takoyaki/issues/114)) ([a8ec609](https://github.com/ternbusty/takoyaki/commit/a8ec60973e13cd4ef44175adb5e3b70e6a3d08b1))
* **deps:** bump gradle-wrapper from 9.9.1 to 9.9.2 ([#115](https://github.com/ternbusty/takoyaki/issues/115)) ([f5e1730](https://github.com/ternbusty/takoyaki/commit/f5e1730df50e009b8214b964a987a8b6fc519c2a))
* **deps:** bump gradle-wrapper from 9.9.2 to 9.9.3 ([e150201](https://github.com/ternbusty/takoyaki/commit/e1502014df75f5b521ff01075df110bffa2332ee))
* **deps:** bump jackson-databind from 2.19.0 to 2.22.0 ([bdb2e02](https://github.com/ternbusty/takoyaki/commit/bdb2e02d42c76f9a672e977f7a61aefe4d96f41b))
* **deps:** bump org.graalvm.buildtools.native from 0.11.1 to 1.1.2 ([#19](https://github.com/ternbusty/takoyaki/issues/19)) ([f517429](https://github.com/ternbusty/takoyaki/commit/f5174296e310022613ecbab24fc97d59a03b6b34))
* **deps:** bump org.graalvm.buildtools.native from 1.1.10 to 1.1.11 ([#78](https://github.com/ternbusty/takoyaki/issues/78)) ([f394d38](https://github.com/ternbusty/takoyaki/commit/f394d38a313d28b07ccf2e50f47379016d132ff3))
* **deps:** bump org.graalvm.buildtools.native from 1.1.11 to 1.1.12 ([#79](https://github.com/ternbusty/takoyaki/issues/79)) ([c9a007f](https://github.com/ternbusty/takoyaki/commit/c9a007f5e3093572ae50f8d0cf17be9d31834b00))
* **deps:** bump org.graalvm.buildtools.native from 1.1.12 to 1.1.13 ([#82](https://github.com/ternbusty/takoyaki/issues/82)) ([d786f3f](https://github.com/ternbusty/takoyaki/commit/d786f3f10b4dc66f010718447ff5c6dd9e4b7275))
* **deps:** bump org.graalvm.buildtools.native from 1.1.13 to 1.1.14 ([#95](https://github.com/ternbusty/takoyaki/issues/95)) ([366e126](https://github.com/ternbusty/takoyaki/commit/366e12691bd63d878b7ccaea6fe9b035a1aa5f41))
* **deps:** bump org.graalvm.buildtools.native from 1.1.14 to 1.1.16 ([#101](https://github.com/ternbusty/takoyaki/issues/101)) ([ca089ce](https://github.com/ternbusty/takoyaki/commit/ca089cee0759abd38120301e4fa76c9fdcf44a4a))
* **deps:** bump org.graalvm.buildtools.native from 1.1.16 to 1.1.18 ([#103](https://github.com/ternbusty/takoyaki/issues/103)) ([52c11a0](https://github.com/ternbusty/takoyaki/commit/52c11a0a796c591ff3dd904fc412c442ea7ea985))
* **deps:** bump org.graalvm.buildtools.native from 1.1.18 to 1.1.19 ([#116](https://github.com/ternbusty/takoyaki/issues/116)) ([f7472d3](https://github.com/ternbusty/takoyaki/commit/f7472d3b97196c8218265bfa014f1b8dce737804))
* **deps:** bump org.graalvm.buildtools.native from 1.1.19 to 1.1.20 ([#121](https://github.com/ternbusty/takoyaki/issues/121)) ([a4e9043](https://github.com/ternbusty/takoyaki/commit/a4e904368d11a1746f684b20de5352ae6c84b82d))
* **deps:** bump org.graalvm.buildtools.native from 1.1.2 to 1.1.3 ([#24](https://github.com/ternbusty/takoyaki/issues/24)) ([ceb67cd](https://github.com/ternbusty/takoyaki/commit/ceb67cd5de089812533bf20b12df8f76103df8c3))
* **deps:** bump org.graalvm.buildtools.native from 1.1.3 to 1.1.4 ([#43](https://github.com/ternbusty/takoyaki/issues/43)) ([e4ef69b](https://github.com/ternbusty/takoyaki/commit/e4ef69bd70245bd5c0afaf84cde0dc90175e915c))
* **deps:** bump org.graalvm.buildtools.native from 1.1.4 to 1.1.5 ([#47](https://github.com/ternbusty/takoyaki/issues/47)) ([f7e1d6e](https://github.com/ternbusty/takoyaki/commit/f7e1d6e84c9f8aa078bcef4ea0dc485b118f9301))
* **deps:** bump org.graalvm.buildtools.native from 1.1.5 to 1.1.6 ([#50](https://github.com/ternbusty/takoyaki/issues/50)) ([5ed0a49](https://github.com/ternbusty/takoyaki/commit/5ed0a490858a44882cbee22ae37d2c8618b8b7a7))
* **deps:** bump org.graalvm.buildtools.native from 1.1.6 to 1.1.7 ([#57](https://github.com/ternbusty/takoyaki/issues/57)) ([4f4bbe6](https://github.com/ternbusty/takoyaki/commit/4f4bbe60beddf9f5166c1a56d7af23e4dd79862a))
* **deps:** bump org.graalvm.buildtools.native from 1.1.7 to 1.1.9 ([#60](https://github.com/ternbusty/takoyaki/issues/60)) ([cb20117](https://github.com/ternbusty/takoyaki/commit/cb201178d8af625da1ba3b5802e1a849a2fbf240))
* **deps:** bump org.graalvm.buildtools.native from 1.1.9 to 1.1.10 ([#70](https://github.com/ternbusty/takoyaki/issues/70)) ([11bdb6e](https://github.com/ternbusty/takoyaki/commit/11bdb6ea3e73c1068334a789fdca0720cf907e4c))
* **deps:** bump org.graalvm.sdk:nativeimage ([#111](https://github.com/ternbusty/takoyaki/issues/111)) ([b0bb3cf](https://github.com/ternbusty/takoyaki/commit/b0bb3cf62333e3d93791905832facfac6938a254))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.0.2 to 25.0.3 ([#20](https://github.com/ternbusty/takoyaki/issues/20)) ([7b8e7bf](https://github.com/ternbusty/takoyaki/commit/7b8e7bf1f45e3f383a5e1978f90808a3cf0d1123))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.0.3 to 25.1.3 ([#41](https://github.com/ternbusty/takoyaki/issues/41)) ([2165bb3](https://github.com/ternbusty/takoyaki/commit/2165bb3872ae0ed7a355aa78475f0c941328e115))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.1.3 to 25.2.4 ([#56](https://github.com/ternbusty/takoyaki/issues/56)) ([cba4200](https://github.com/ternbusty/takoyaki/commit/cba4200780a538742fddb71fb0daa9061c5ec920))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.2.4 to 25.3.4.1 ([#76](https://github.com/ternbusty/takoyaki/issues/76)) ([5313945](https://github.com/ternbusty/takoyaki/commit/5313945e6431036e1b3591f7a2993ead677fb0c7))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.3.4.1 to 25.4.4.1.1 ([#97](https://github.com/ternbusty/takoyaki/issues/97)) ([8aa53d8](https://github.com/ternbusty/takoyaki/commit/8aa53d8ae17ed18c6b24933877db861c6da3f8ba))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.5.5.0.3 to 25.6.5.1 ([#122](https://github.com/ternbusty/takoyaki/issues/122)) ([b4eb0bf](https://github.com/ternbusty/takoyaki/commit/b4eb0bf5439595b5981f649b06da6d425341376e))
* **deps:** bump org.junit:junit-bom from 5.11.4 to 6.1.0 ([#9](https://github.com/ternbusty/takoyaki/issues/9)) ([2e972ef](https://github.com/ternbusty/takoyaki/commit/2e972ef7d74218dc15935b2e53ac3442455768e1))
* **deps:** bump org.junit:junit-bom from 6.1.0 to 6.1.1 ([#23](https://github.com/ternbusty/takoyaki/issues/23)) ([7f48e78](https://github.com/ternbusty/takoyaki/commit/7f48e78bb776de1c1297c76607f74afeccb41716))
* **deps:** bump org.junit:junit-bom from 6.1.1 to 6.1.2 ([#44](https://github.com/ternbusty/takoyaki/issues/44)) ([7c050d6](https://github.com/ternbusty/takoyaki/commit/7c050d6219f34af9ce34d6026e7bbf669f249465))
* **deps:** bump org.junit:junit-bom from 6.1.2 to 6.1.3 ([#59](https://github.com/ternbusty/takoyaki/issues/59)) ([f81dcbf](https://github.com/ternbusty/takoyaki/commit/f81dcbf15fb980048e7702cc77f69af5a195b4c8))
* **deps:** bump org.mockito:mockito-core from 5.20.0 to 5.23.0 ([#7](https://github.com/ternbusty/takoyaki/issues/7)) ([bb0d607](https://github.com/ternbusty/takoyaki/commit/bb0d607edcb1c192624a9bc31f50c5a8af23b1d4))
* **deps:** bump org.mockito:mockito-core from 5.23.0 to 5.24.0 ([#94](https://github.com/ternbusty/takoyaki/issues/94)) ([72d40ec](https://github.com/ternbusty/takoyaki/commit/72d40ecac2f85eb8f78acf20b1ea5751d739a041))
* **deps:** bump org.mockito:mockito-core from 5.24.0 to 5.25.0 ([#123](https://github.com/ternbusty/takoyaki/issues/123)) ([9fa3d83](https://github.com/ternbusty/takoyaki/commit/9fa3d834a3dfc2d4c479e70c7918e3a5375c28c6))
* **deps:** bump org.mockito:mockito-junit-jupiter from 5.20.0 to 5.23.0 ([#8](https://github.com/ternbusty/takoyaki/issues/8)) ([8f4af60](https://github.com/ternbusty/takoyaki/commit/8f4af60afecb8a936817600904cddef49d1e1848))
* **deps:** bump org.mockito:mockito-junit-jupiter from 5.23.0 to 5.24.0 ([#96](https://github.com/ternbusty/takoyaki/issues/96)) ([3ba4938](https://github.com/ternbusty/takoyaki/commit/3ba4938ebdbb22f08656a77bd77add727bdd83a7))
* **deps:** bump org.mockito:mockito-junit-jupiter from 5.24.0 to 5.25.0 ([#120](https://github.com/ternbusty/takoyaki/issues/120)) ([8fb17af](https://github.com/ternbusty/takoyaki/commit/8fb17af26ed1a001cddc222f16d789419f72c094))

## [0.6.1](https://github.com/ternbusty/takoyaki/compare/v0.6.0...v0.6.1) (2026-11-08)


### ⚡ Performance Improvements

* **ffm:** pass glibc's sockaddr unions through constant handles ([#109](https://github.com/ternbusty/takoyaki/issues/109)) ([66656de](https://github.com/ternbusty/takoyaki/commit/66656de80f602b29354c585fb55e02b64e9d08db))

## [0.6.0](https://github.com/ternbusty/takoyaki/compare/v0.5.1...v0.6.0) (2026-11-08)


### 🎉 Features

* **build:** build a fully static x86_64 binary with musl ([#106](https://github.com/ternbusty/takoyaki/issues/106)) ([5f0313f](https://github.com/ternbusty/takoyaki/commit/5f0313f324b0795291520480b4cc21e74ba282e5))


### ⚡ Performance Improvements

* **ffm:** generate struct accessors with constant offsets ([#104](https://github.com/ternbusty/takoyaki/issues/104)) ([8f03b17](https://github.com/ternbusty/takoyaki/commit/8f03b1773d2d3c55380c4250f0e91d3da08b60f5))

## [0.5.1](https://github.com/ternbusty/takoyaki/compare/v0.5.0...v0.5.1) (2026-11-02)


### 🔗 Dependencies

* **deps:** bump gradle-wrapper from 9.7.1 to 9.8.0 ([#98](https://github.com/ternbusty/takoyaki/issues/98)) ([c01a879](https://github.com/ternbusty/takoyaki/commit/c01a87928fd4dbd31d2afca62d47262430402d30))
* **deps:** bump gradle-wrapper from 9.8.0 to 9.8.1 ([#100](https://github.com/ternbusty/takoyaki/issues/100)) ([5807d0c](https://github.com/ternbusty/takoyaki/commit/5807d0c17cccfc76c2ac7b3a039b760617083cd2))
* **deps:** bump gradle-wrapper from 9.8.1 to 9.8.2 ([#102](https://github.com/ternbusty/takoyaki/issues/102)) ([5134f16](https://github.com/ternbusty/takoyaki/commit/5134f168b637af8e43063518478c361bba6b5adc))
* **deps:** bump org.graalvm.buildtools.native from 1.1.13 to 1.1.14 ([#95](https://github.com/ternbusty/takoyaki/issues/95)) ([366e126](https://github.com/ternbusty/takoyaki/commit/366e12691bd63d878b7ccaea6fe9b035a1aa5f41))
* **deps:** bump org.graalvm.buildtools.native from 1.1.14 to 1.1.16 ([#101](https://github.com/ternbusty/takoyaki/issues/101)) ([ca089ce](https://github.com/ternbusty/takoyaki/commit/ca089cee0759abd38120301e4fa76c9fdcf44a4a))
* **deps:** bump org.graalvm.buildtools.native from 1.1.16 to 1.1.18 ([#103](https://github.com/ternbusty/takoyaki/issues/103)) ([52c11a0](https://github.com/ternbusty/takoyaki/commit/52c11a0a796c591ff3dd904fc412c442ea7ea985))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.3.4.1 to 25.4.4.1.1 ([#97](https://github.com/ternbusty/takoyaki/issues/97)) ([8aa53d8](https://github.com/ternbusty/takoyaki/commit/8aa53d8ae17ed18c6b24933877db861c6da3f8ba))
* **deps:** bump org.mockito:mockito-core from 5.23.0 to 5.24.0 ([#94](https://github.com/ternbusty/takoyaki/issues/94)) ([72d40ec](https://github.com/ternbusty/takoyaki/commit/72d40ecac2f85eb8f78acf20b1ea5751d739a041))
* **deps:** bump org.mockito:mockito-junit-jupiter from 5.23.0 to 5.24.0 ([#96](https://github.com/ternbusty/takoyaki/issues/96)) ([3ba4938](https://github.com/ternbusty/takoyaki/commit/3ba4938ebdbb22f08656a77bd77add727bdd83a7))

## [0.5.0](https://github.com/ternbusty/takoyaki/compare/v0.4.1...v0.5.0) (2026-09-24)


### 🎉 Features

* **ioloop:** replace platform threads with epoll IoLoop + virtual threads ([#84](https://github.com/ternbusty/takoyaki/issues/84)) ([4356c5e](https://github.com/ternbusty/takoyaki/commit/4356c5e93cbbf8fc256f25c3536eaf2b32176f8d))


### 🐛 Bug Fixes

* **console:** stop blocking on the pty master from virtual threads ([#90](https://github.com/ternbusty/takoyaki/issues/90)) ([30319d7](https://github.com/ternbusty/takoyaki/commit/30319d7508175a64a998fd20b8bfa4a1a890c3d9))
* **create:** avoid SubstrateVM safepoint deadlock after fork ([#85](https://github.com/ternbusty/takoyaki/issues/85)) ([901a289](https://github.com/ternbusty/takoyaki/commit/901a28959c4402a4f0e73b426134ab341496e347))
* **ioloop:** keep the virtual thread scheduler to one carrier at run time ([#87](https://github.com/ternbusty/takoyaki/issues/87)) ([d17a3eb](https://github.com/ternbusty/takoyaki/commit/d17a3eb6e7b270d3e8db1252c2e0a92d17cff1c2))
* **rootfs:** keep /dev/ptmx as pts/ptmx and remount a read-only /dev last ([#91](https://github.com/ternbusty/takoyaki/issues/91)) ([dd7eb37](https://github.com/ternbusty/takoyaki/commit/dd7eb379c9edd362f09f616c1ac39bf55a103c7f))


### ⚡ Performance Improvements

* **build:** disable SecurityServicesFeature to trim unused crypto from binary ([#86](https://github.com/ternbusty/takoyaki/issues/86)) ([9d5cecb](https://github.com/ternbusty/takoyaki/commit/9d5cecb31e152a492cf16c8c04cbf64895efee46))
* **create:** spawn stage-1 directly into the container cgroup ([#92](https://github.com/ternbusty/takoyaki/issues/92)) ([e97abeb](https://github.com/ternbusty/takoyaki/commit/e97abebcef76b164fe0d3d35eafc43653f150b50))
* **ffm:** call jextract bindings through constant downcall handles ([#88](https://github.com/ternbusty/takoyaki/issues/88)) ([fbc69f8](https://github.com/ternbusty/takoyaki/commit/fbc69f83a5ab133aa790fec2f6b3b5563463ad0d))


### 🔗 Dependencies

* **deps:** bump org.graalvm.buildtools.native from 1.1.11 to 1.1.12 ([#79](https://github.com/ternbusty/takoyaki/issues/79)) ([c9a007f](https://github.com/ternbusty/takoyaki/commit/c9a007f5e3093572ae50f8d0cf17be9d31834b00))
* **deps:** bump org.graalvm.buildtools.native from 1.1.12 to 1.1.13 ([#82](https://github.com/ternbusty/takoyaki/issues/82)) ([d786f3f](https://github.com/ternbusty/takoyaki/commit/d786f3f10b4dc66f010718447ff5c6dd9e4b7275))

## [0.4.1](https://github.com/ternbusty/takoyaki/compare/v0.4.0...v0.4.1) (2026-09-08)


### 🐛 Bug Fixes

* **cli:** report the real runtime name and version in --version and help ([#77](https://github.com/ternbusty/takoyaki/issues/77)) ([4d66e03](https://github.com/ternbusty/takoyaki/commit/4d66e0329a4dada4061175a03de001194e6b87b3))


### 🔗 Dependencies

* **deps:** bump gradle-wrapper from 9.7.0 to 9.7.1 ([#72](https://github.com/ternbusty/takoyaki/issues/72)) ([293e40f](https://github.com/ternbusty/takoyaki/commit/293e40f7465ff763dd3d156e2b4de09ca3f06637))
* **deps:** bump org.graalvm.buildtools.native from 1.1.10 to 1.1.11 ([#78](https://github.com/ternbusty/takoyaki/issues/78)) ([f394d38](https://github.com/ternbusty/takoyaki/commit/f394d38a313d28b07ccf2e50f47379016d132ff3))
* **deps:** bump org.graalvm.buildtools.native from 1.1.9 to 1.1.10 ([#70](https://github.com/ternbusty/takoyaki/issues/70)) ([11bdb6e](https://github.com/ternbusty/takoyaki/commit/11bdb6ea3e73c1068334a789fdca0720cf907e4c))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.2.4 to 25.3.4.1 ([#76](https://github.com/ternbusty/takoyaki/issues/76)) ([5313945](https://github.com/ternbusty/takoyaki/commit/5313945e6431036e1b3591f7a2993ead677fb0c7))

## [0.4.0](https://github.com/ternbusty/takoyaki/compare/v0.3.2...v0.4.0) (2026-08-23)


### 🎉 Features

* **security:** CVE-2019-5736 exe-seal mitigation ([#66](https://github.com/ternbusty/takoyaki/issues/66)) ([09b54b6](https://github.com/ternbusty/takoyaki/commit/09b54b6ddc69a616afb408398f9553e85f8a94d8))
* **selinux:** set keycreate label before session keyring join ([#68](https://github.com/ternbusty/takoyaki/issues/68)) ([cac159a](https://github.com/ternbusty/takoyaki/commit/cac159a1db6c1966ed7c17bd8fc2cec66c63a046))
* **test:** add runc bats integration test suite ([#63](https://github.com/ternbusty/takoyaki/issues/63)) ([e62e54c](https://github.com/ternbusty/takoyaki/commit/e62e54c873c7d6911ea083b946f5cfe9fc4059d0))


### 🐛 Bug Fixes

* **ci:** add jextract install step to release workflow ([#61](https://github.com/ternbusty/takoyaki/issues/61)) ([3944fe6](https://github.com/ternbusty/takoyaki/commit/3944fe61a062636c386e2b1797466e8134e0e0ad))
* **mount:** open_tree + move_mount for userns inaccessible bind sources ([#64](https://github.com/ternbusty/takoyaki/issues/64)) ([e1bc57d](https://github.com/ternbusty/takoyaki/commit/e1bc57d4b53d5082f5040edc297f5b89aac9f9c4))
* move IdmapHelper fork child to C to avoid SubstrateVM post-fork hang ([#69](https://github.com/ternbusty/takoyaki/issues/69)) ([031d37b](https://github.com/ternbusty/takoyaki/commit/031d37b700f174dda29ff10a191f8e0944a82ff7))
* **tests:** scale bats timeout by test count, drop daily cron ([#65](https://github.com/ternbusty/takoyaki/issues/65)) ([b77b74b](https://github.com/ternbusty/takoyaki/commit/b77b74b1cfb0a5cb37c4ef043542f0665e368807))

## [0.3.2](https://github.com/ternbusty/takoyaki/compare/v0.3.1...v0.3.2) (2026-08-17)


### 🔗 Dependencies

* **deps:** bump gradle-wrapper from 9.6.1 to 9.7.0 ([#58](https://github.com/ternbusty/takoyaki/issues/58)) ([6c588b9](https://github.com/ternbusty/takoyaki/commit/6c588b9013535ca4f5c4560ec14d48b3489a6afe))
* **deps:** bump org.graalvm.buildtools.native from 1.1.5 to 1.1.6 ([#50](https://github.com/ternbusty/takoyaki/issues/50)) ([5ed0a49](https://github.com/ternbusty/takoyaki/commit/5ed0a490858a44882cbee22ae37d2c8618b8b7a7))
* **deps:** bump org.graalvm.buildtools.native from 1.1.6 to 1.1.7 ([#57](https://github.com/ternbusty/takoyaki/issues/57)) ([4f4bbe6](https://github.com/ternbusty/takoyaki/commit/4f4bbe60beddf9f5166c1a56d7af23e4dd79862a))
* **deps:** bump org.graalvm.buildtools.native from 1.1.7 to 1.1.9 ([#60](https://github.com/ternbusty/takoyaki/issues/60)) ([cb20117](https://github.com/ternbusty/takoyaki/commit/cb201178d8af625da1ba3b5802e1a849a2fbf240))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.1.3 to 25.2.4 ([#56](https://github.com/ternbusty/takoyaki/issues/56)) ([cba4200](https://github.com/ternbusty/takoyaki/commit/cba4200780a538742fddb71fb0daa9061c5ec920))
* **deps:** bump org.junit:junit-bom from 6.1.2 to 6.1.3 ([#59](https://github.com/ternbusty/takoyaki/issues/59)) ([f81dcbf](https://github.com/ternbusty/takoyaki/commit/f81dcbf15fb980048e7702cc77f69af5a195b4c8))

## [0.3.1](https://github.com/ternbusty/takoyaki/compare/v0.3.0...v0.3.1) (2026-07-21)


### 🐛 Bug Fixes

* **examples:** add inheritable to busybox-sleep capability sets ([#48](https://github.com/ternbusty/takoyaki/issues/48)) ([cbec78a](https://github.com/ternbusty/takoyaki/commit/cbec78a6b8eb68bc5708388bc199c4f9316917b6))


### 🔗 Dependencies

* **deps:** bump org.graalvm.buildtools.native from 1.1.4 to 1.1.5 ([#47](https://github.com/ternbusty/takoyaki/issues/47)) ([f7e1d6e](https://github.com/ternbusty/takoyaki/commit/f7e1d6e84c9f8aa078bcef4ea0dc485b118f9301))

## [0.3.0](https://github.com/ternbusty/takoyaki/compare/v0.2.0...v0.3.0) (2026-07-20)


### 🎉 Features

* **cgroup:** honour cpu.burst / cpu.idle, hugepageLimits and blockIO ([#39](https://github.com/ternbusty/takoyaki/issues/39)) ([2f6f8d1](https://github.com/ternbusty/takoyaki/commit/2f6f8d115f1544e8a7cdf0d10e3d8b3b149988d9))
* **seccomp:** translate filter flags, reject NOTIFY-on-write, validate errno ([#36](https://github.com/ternbusty/takoyaki/issues/36)) ([195ded2](https://github.com/ternbusty/takoyaki/commit/195ded236a593b1ef6076ed1cf183eaa5f4dfc28))


### 🐛 Bug Fixes

* **capability:** warn on unknown cap names, pre-check ambient raise ([#37](https://github.com/ternbusty/takoyaki/issues/37)) ([02f8a22](https://github.com/ternbusty/takoyaki/commit/02f8a22c09bf53e05ac3eeaad3aec9dec8a41348))
* **exec:** apply the container's process restrictions instead of bare setns ([#46](https://github.com/ternbusty/takoyaki/issues/46)) ([70edfc4](https://github.com/ternbusty/takoyaki/commit/70edfc44fa6302c208f5d4459a5fd1206bb86247))
* **rootfs:** add /dev/console to the default bind-mount set ([#40](https://github.com/ternbusty/takoyaki/issues/40)) ([10d159f](https://github.com/ternbusty/takoyaki/commit/10d159fa784ea5234565848c80f99125f928275b))


### ⚡ Performance Improvements

* **seccomp:** switch to binary-tree matching once the rule set exceeds 32 ([#38](https://github.com/ternbusty/takoyaki/issues/38)) ([273dbb6](https://github.com/ternbusty/takoyaki/commit/273dbb6240cc8fa47679baef99de31967e1b17a2))


### 🔗 Dependencies

* **deps:** bump org.graalvm.buildtools.native from 1.1.3 to 1.1.4 ([#43](https://github.com/ternbusty/takoyaki/issues/43)) ([e4ef69b](https://github.com/ternbusty/takoyaki/commit/e4ef69bd70245bd5c0afaf84cde0dc90175e915c))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.0.3 to 25.1.3 ([#41](https://github.com/ternbusty/takoyaki/issues/41)) ([2165bb3](https://github.com/ternbusty/takoyaki/commit/2165bb3872ae0ed7a355aa78475f0c941328e115))
* **deps:** bump org.junit:junit-bom from 6.1.1 to 6.1.2 ([#44](https://github.com/ternbusty/takoyaki/issues/44)) ([7c050d6](https://github.com/ternbusty/takoyaki/commit/7c050d6219f34af9ce34d6026e7bbf669f249465))

## [0.2.0](https://github.com/ternbusty/takoyaki/compare/v0.1.1...v0.2.0) (2026-07-05)


### 🎉 Features

* **cgroup:** parse and apply resources.unified, warn on realtime CPU ([#35](https://github.com/ternbusty/takoyaki/issues/35)) ([6713d0b](https://github.com/ternbusty/takoyaki/commit/6713d0bd699e164bac53bd4699a4dcd90d228de1))
* **seccomp:** load conditionally on NNP to align with runc / youki ([#28](https://github.com/ternbusty/takoyaki/issues/28)) ([ee8d859](https://github.com/ternbusty/takoyaki/commit/ee8d859efdfdedc631aef134147c47092d9404fd))


### 🐛 Bug Fixes

* **hooks:** always clear env before running a hook ([#34](https://github.com/ternbusty/takoyaki/issues/34)) ([bf9545b](https://github.com/ternbusty/takoyaki/commit/bf9545b62ddc839705576fd809791783be30ea0e))
* **hooks:** run createContainer and startContainer inside the init ([#31](https://github.com/ternbusty/takoyaki/issues/31)) ([8f9a172](https://github.com/ternbusty/takoyaki/commit/8f9a1720391ee6f19b19488a433d7cda5e477566))
* **seccomp:** abort init when seccomp_load fails instead of silently continuing ([#33](https://github.com/ternbusty/takoyaki/issues/33)) ([bedf686](https://github.com/ternbusty/takoyaki/commit/bedf686c07d3ce590bafb74e4172379f3513832c))
* **sysctl:** reject non-namespaced keys before writing ([#27](https://github.com/ternbusty/takoyaki/issues/27)) ([12ab645](https://github.com/ternbusty/takoyaki/commit/12ab64507e3b0a8894325794583211d01861e05a))
* **usermap:** only write setgroups=deny when writing gid_map directly ([#32](https://github.com/ternbusty/takoyaki/issues/32)) ([ebc2aef](https://github.com/ternbusty/takoyaki/commit/ebc2aef4e71186aa3dcf9b40d15c4aa3731f2f7b))


### ⚡ Performance Improvements

* add run subcommand that does create + start + wait + delete in one process ([#18](https://github.com/ternbusty/takoyaki/issues/18)) ([26e9638](https://github.com/ternbusty/takoyaki/commit/26e963894365153b624bcaee6c64ef81d78753f6))
* cold start optimizations (-12 ms TOTAL, -34% --version) ([6842e0f](https://github.com/ternbusty/takoyaki/commit/6842e0fdba6246d11bf842dfc0739a1f3c4c647d))
* replace jackson-databind with a hand-rolled JSON codec ([#16](https://github.com/ternbusty/takoyaki/issues/16)) ([483f25a](https://github.com/ternbusty/takoyaki/commit/483f25aae1e13c0ab0c176036fd1c52ae27cd847))
* trim glibc locale init and drop picocli ([#15](https://github.com/ternbusty/takoyaki/issues/15)) ([faa0af3](https://github.com/ternbusty/takoyaki/commit/faa0af36d7e3238607075337327c3375ac10612a))


### 🔗 Dependencies

* **deps:** bump gradle-wrapper from 9.5.1 to 9.6.1 ([#25](https://github.com/ternbusty/takoyaki/issues/25)) ([35509c3](https://github.com/ternbusty/takoyaki/commit/35509c3e913a711c47f0c03114fcd41c6fa00642))
* **deps:** bump org.graalvm.buildtools.native from 0.11.1 to 1.1.2 ([#19](https://github.com/ternbusty/takoyaki/issues/19)) ([f517429](https://github.com/ternbusty/takoyaki/commit/f5174296e310022613ecbab24fc97d59a03b6b34))
* **deps:** bump org.graalvm.buildtools.native from 1.1.2 to 1.1.3 ([#24](https://github.com/ternbusty/takoyaki/issues/24)) ([ceb67cd](https://github.com/ternbusty/takoyaki/commit/ceb67cd5de089812533bf20b12df8f76103df8c3))
* **deps:** bump org.graalvm.sdk:nativeimage from 25.0.2 to 25.0.3 ([#20](https://github.com/ternbusty/takoyaki/issues/20)) ([7b8e7bf](https://github.com/ternbusty/takoyaki/commit/7b8e7bf1f45e3f383a5e1978f90808a3cf0d1123))
* **deps:** bump org.junit:junit-bom from 6.1.0 to 6.1.1 ([#23](https://github.com/ternbusty/takoyaki/issues/23)) ([7f48e78](https://github.com/ternbusty/takoyaki/commit/7f48e78bb776de1c1297c76607f74afeccb41716))

## [0.1.1](https://github.com/ternbusty/takoyaki/compare/v0.1.0...v0.1.1) (2026-06-11)


### 🎉 Features

* **hooks,kill:** make prestart hook failure abort create; parse kill signal first ([777afc8](https://github.com/ternbusty/takoyaki/commit/777afc817508c80bb2f7b33b5b1e96354b91320a))


### 🐛 Bug Fixes

* **build:** import java.time.Duration in build.gradle.kts ([f3612d5](https://github.com/ternbusty/takoyaki/commit/f3612d53760282ef101726602760dc22bbb5c2ac))
* **cgroup:** retry rmdir until it succeeds; CI was still racing teardown ([0da7bcf](https://github.com/ternbusty/takoyaki/commit/0da7bcfcd0f01f6d3144111892900b8cae2eee61))
* **cgroup:** use cgroup.kill + procs poll to avoid rmdir EBUSY race ([a11d2cc](https://github.com/ternbusty/takoyaki/commit/a11d2cced9108d9fa811f82f4432e4be239e65da))
* **create,start:** move process.args validation from create to start ([54e1f96](https://github.com/ternbusty/takoyaki/commit/54e1f9673937bf0941b83e4265eefa1897434b36))
* **start:** revert process.args validation; runtime-tools wants no error ([2bb9ae2](https://github.com/ternbusty/takoyaki/commit/2bb9ae2376d84560391a193d7923d3ed58f2d0f3))


### 🔗 Dependencies

* **deps:** bump com.fasterxml.jackson.datatype:jackson-datatype-jdk8 ([#10](https://github.com/ternbusty/takoyaki/issues/10)) ([9033ed2](https://github.com/ternbusty/takoyaki/commit/9033ed2436eb7700530e775d5bb325c63e24d933))
* **deps:** bump jackson-databind from 2.19.0 to 2.22.0 ([bdb2e02](https://github.com/ternbusty/takoyaki/commit/bdb2e02d42c76f9a672e977f7a61aefe4d96f41b))
* **deps:** bump org.junit:junit-bom from 5.11.4 to 6.1.0 ([#9](https://github.com/ternbusty/takoyaki/issues/9)) ([2e972ef](https://github.com/ternbusty/takoyaki/commit/2e972ef7d74218dc15935b2e53ac3442455768e1))
* **deps:** bump org.mockito:mockito-core from 5.20.0 to 5.23.0 ([#7](https://github.com/ternbusty/takoyaki/issues/7)) ([bb0d607](https://github.com/ternbusty/takoyaki/commit/bb0d607edcb1c192624a9bc31f50c5a8af23b1d4))
* **deps:** bump org.mockito:mockito-junit-jupiter from 5.20.0 to 5.23.0 ([#8](https://github.com/ternbusty/takoyaki/issues/8)) ([8f4af60](https://github.com/ternbusty/takoyaki/commit/8f4af60afecb8a936817600904cddef49d1e1848))

## 0.1.0 (2026-06-10)


### 🎉 Features

* add bootstrap C constructor for two-stage namespace setup ([87bbd33](https://github.com/ternbusty/takoyaki/commit/87bbd33015ae68bec66ef9ca2996136f64161042))
* add capability, rlimit, setgroups, and close_range support ([c34d59d](https://github.com/ternbusty/takoyaki/commit/c34d59dbe855d43c6ded83b4fbc0a1a971ee9c04))
* add main and init process orchestration ([ae5c977](https://github.com/ternbusty/takoyaki/commit/ae5c9773d071aea656b908bed8611fceb0337589))
* add oci spec, container state, and runtime config ([7e465c3](https://github.com/ternbusty/takoyaki/commit/7e465c329f99df3da4b3c2778be2bfae9b40120b))
* add panama ffm wrappers for libc and bootstrap symbol ([5925cef](https://github.com/ternbusty/takoyaki/commit/5925cef225007974e72068ddb41a5b808716543f))
* add rootfs pivot, cgroup v2 setup, and namespace flag mapping ([63569d7](https://github.com/ternbusty/takoyaki/commit/63569d707b0025f548dbf2d03a6dc7092642d0c7))
* add runc-compatible cli with create/start/state/kill/delete ([6ab1ebc](https://github.com/ternbusty/takoyaki/commit/6ab1ebc854b20c22aa211ec5eca701f0bbb1a6c8))
* add seccomp filter via libseccomp ffm bindings ([18b11fb](https://github.com/ternbusty/takoyaki/commit/18b11fbba7512b1c175427c23ddca9b4eb6e7518))
* add structured logger and jackson json codec ([0a5f3f5](https://github.com/ternbusty/takoyaki/commit/0a5f3f52316696b58a598b7c2a5a8ba19006e9df))
* add unix socket notify and sync channel ipc ([527199c](https://github.com/ternbusty/takoyaki/commit/527199ccf316cda0fb6e77041b39a4b66eabb17b))
* **apparmor:** add profile staging via /proc/self/attr/exec ([327d992](https://github.com/ternbusty/takoyaki/commit/327d9921ebe7545dd4972b5403df2a39b471858b))
* **bootstrap:** use clone3 with pidfd, fall back to clone ([debc84a](https://github.com/ternbusty/takoyaki/commit/debc84af38c1fa5004623fd744230df46c12ab5f))
* **cgroup:** add applyLimitsOnly entry point for update command ([8f3bf2f](https://github.com/ternbusty/takoyaki/commit/8f3bf2f97bbef8fa7cfb5904f95ab989beccf50c))
* **cgroup:** emit bpf program for linux.resources.devices and attach ([dd4e17e](https://github.com/ternbusty/takoyaki/commit/dd4e17ec4ac7d309ad4afc63c0c2e73147e9e11b))
* **cgroup:** write cpuset.cpus and cpuset.mems for cpu controller ([db1dd3f](https://github.com/ternbusty/takoyaki/commit/db1dd3f40145e8ee9aad3b73dbb99b39b56a7c01))
* **cli:** add events subcommand for resource stats stream ([c4655fa](https://github.com/ternbusty/takoyaki/commit/c4655fa9c29a3de0b736cb74f0b101edfdc026b0))
* **cli:** add exec subcommand via setns to join existing namespaces ([a9c81c0](https://github.com/ternbusty/takoyaki/commit/a9c81c0213a79b6fae1ce6aace8be87c6da9f9c3))
* **cli:** add list and ps subcommands ([a248ff6](https://github.com/ternbusty/takoyaki/commit/a248ff6de8bc42494a49bde8b9e8af070e6519fd))
* **cli:** add pause and resume via cgroup.freeze ([2a64834](https://github.com/ternbusty/takoyaki/commit/2a6483417d2cd7737b687e8b732a2f54674ea68e))
* **cli:** add update subcommand for runtime resource changes ([714647f](https://github.com/ternbusty/takoyaki/commit/714647f12e477a717d68925b16a4fb74841f6e88))
* **cli:** register new subcommands on TakoyakiRoot ([0d8e8d5](https://github.com/ternbusty/takoyaki/commit/0d8e8d55f6b8f5fd724fa96532eb56c6d15ef8ed))
* **console:** allocate pty and ship master fd via console-socket ([c76fdda](https://github.com/ternbusty/takoyaki/commit/c76fdda259effb4f3462dd4d28f57ee3603990c8))
* **hooks:** add lifecycle hook runner with stdin state pipe ([ea79a23](https://github.com/ternbusty/takoyaki/commit/ea79a239ccb8d8c23f817b4b5edf5a2f4d7e8688))
* **hooks:** integrate lifecycle hooks in main/start/delete ([a09cb8f](https://github.com/ternbusty/takoyaki/commit/a09cb8f95257c7eaf5eb241d775987687fe9bcd3))
* **init:** wire new hardening modules and switch to setres*/non-dumpable ([35d8246](https://github.com/ternbusty/takoyaki/commit/35d8246cd172ae251f9bbcafe8707ebbb483951a))
* **init:** wire selinux, keyring, timens offsets, and reflect-config additions ([2102152](https://github.com/ternbusty/takoyaki/commit/21021528f29c843e13b72ad15dd295bd484fd5d7))
* **ipc:** add SCM_RIGHTS sendmsg/recvmsg helper for fd passing ([ac31034](https://github.com/ternbusty/takoyaki/commit/ac3103426ae52eee12a8b406188dd886098dcdee))
* link libseccomp at NEEDED to drop explicit preload ([907e35e](https://github.com/ternbusty/takoyaki/commit/907e35e9b197fb1fbc6070a3e64dc914e8452d31))
* **namespace:** unshare cgroup and time namespaces in bootstrap ([868b29c](https://github.com/ternbusty/takoyaki/commit/868b29ca0575d3925e877145e4a4db58386b37d1))
* **network:** add loopback interface up via ioctl ([c7e6080](https://github.com/ternbusty/takoyaki/commit/c7e6080925f6e94ccff94b5982ae56bca04da60a))
* **oci:** pass more of opencontainers/runtime-tools validation suite ([d9b582c](https://github.com/ternbusty/takoyaki/commit/d9b582c4faad553fb2f657e0c796c1ab3d3522c2))
* **oci:** pass more validation tests — namespace path, rootfsPropagation, oom, rlimits ([da7807c](https://github.com/ternbusty/takoyaki/commit/da7807cd1e7b5b57d9b9b3c55f7a3088ae6c4f22))
* **rootfs:** add device creation via mknod with bind fallback ([c09ed80](https://github.com/ternbusty/takoyaki/commit/c09ed8028dceece4d3e8a8fd743cdbe08ca118d4))
* **rootfs:** add idmap mount primitive (open_tree + mount_setattr + move_mount) ([62c6941](https://github.com/ternbusty/takoyaki/commit/62c69417045596e2610cd7b1eb90801b7f715669))
* **rootfs:** auto-generate /etc/passwd and /etc/group entries ([74587a3](https://github.com/ternbusty/takoyaki/commit/74587a36b4b672561a4487511734104cd0510330))
* **rootfs:** default MS_NOSUID on rootfs bind ([89706b5](https://github.com/ternbusty/takoyaki/commit/89706b5e799441aeb6a3c7e6a2b41b81ce61215d))
* **rootfs:** mask sensitive paths and read-only remount paths ([4897162](https://github.com/ternbusty/takoyaki/commit/4897162315244a108845431d751deb3a2b07cfd3))
* **rootfs:** wire idmap mount via helper-spawned user namespace ([53ad779](https://github.com/ternbusty/takoyaki/commit/53ad7790c98f4958d9a3fc212a56cf49710441f1))
* **rootless:** use newuidmap/newgidmap helpers for multi-range maps ([b80af02](https://github.com/ternbusty/takoyaki/commit/b80af0217605591eedc76d039099cf4e64097198))
* **seccomp:** forward SCMP_ACT_NOTIFY fd to listenerPath via host-prepared socket ([cee91c1](https://github.com/ternbusty/takoyaki/commit/cee91c1f4af14395ed4666ecbf0dcdec57008973))
* **seccomp:** support arg-conditional rules and report notify fd ([adea061](https://github.com/ternbusty/takoyaki/commit/adea06109c5423ae103fc691753f0a0931e97d66))
* **security:** join new kernel session keyring per container ([3a9d185](https://github.com/ternbusty/takoyaki/commit/3a9d18597ccb9f947af357d89082c6eb9995a3ba))
* **selinux:** apply selinuxLabel via /proc/self/attr/exec ([0d25da5](https://github.com/ternbusty/takoyaki/commit/0d25da56eaeb8b620a2805c264b69bd6f52da12e))
* **spec:** add cpuset/timeOffsets/deviceCgroup/per-mount-propagation fields ([5736072](https://github.com/ternbusty/takoyaki/commit/57360727b7e808850f79a1ee1aff00e11fa88d29))
* **spec:** add hooks, annotations, sysctl, apparmor fields to oci spec ([72bd492](https://github.com/ternbusty/takoyaki/commit/72bd492d7bbc36c5a026f0972872d106b1d4ba9f))
* **syscall:** add setresuid/setresgid, mknod, ioctl wrappers ([be8ec32](https://github.com/ternbusty/takoyaki/commit/be8ec321f12048fa142e25e44632200723472f71))
* **sysctl:** add module to apply oci linux.sysctl to /proc/sys ([e8c248c](https://github.com/ternbusty/takoyaki/commit/e8c248c97d8e08a301bf0a7dafc2eb00a042002f))
* **time-ns:** apply linux.timeOffsets to /proc/self/timens_offsets ([632de84](https://github.com/ternbusty/takoyaki/commit/632de8486fb7c4a94de3f8f85c011841368874c7))


### 🐛 Bug Fixes

* **apparmor:** drop securityfs presence check that always fails post-pivot ([458a967](https://github.com/ternbusty/takoyaki/commit/458a9677aaf772564d0a7d06b6b6f375e8a54548))
* **apparmor:** try /proc/self/attr/apparmor/exec before legacy attr/exec ([881d242](https://github.com/ternbusty/takoyaki/commit/881d242bd1c5265ad2388077382e973a572bb59a))
* **devices,ci:** pre-pend OCI default device allows; flatten tarball; skip v1 cgroup tests ([dc11130](https://github.com/ternbusty/takoyaki/commit/dc1113032f70a33bfa7a900ef7ee1a1d235a5793))
* **idmap:** set up helper userns from main process, swap uid_map direction ([7ed1831](https://github.com/ternbusty/takoyaki/commit/7ed183198ca0db2417efee67f9dabcc8e4e0de85))
* **native-image:** register seccomp_rule_add_array foreign descriptor ([4cb86e5](https://github.com/ternbusty/takoyaki/commit/4cb86e5fd5b23e819818842da66674db5843183f))
* preserve MS_NOSUID across readonly remount; resolve bundle to absolute path ([e4253a5](https://github.com/ternbusty/takoyaki/commit/e4253a53fda9d262d572641f8adede07d0181d2e))
* **timens,bind-ro:** apply timens offsets pre-exec; remount bind for access flags ([33df491](https://github.com/ternbusty/takoyaki/commit/33df49187414f90d272719d3f430bf9a129e3c29))


### 🔧 Miscellaneous Chores

* configure native-image ffm downcalls and jackson reflection ([285e381](https://github.com/ternbusty/takoyaki/commit/285e3811702bd0a91752963749ca896b190cb7be))
* register ffm descriptors for pty, sendmsg, mknod, ioctl ([d84cc55](https://github.com/ternbusty/takoyaki/commit/d84cc5569f846f57d86a4adad00ff6bb3d35de96))
* scaffold gradle project with wrapper and build caching ([c26a50a](https://github.com/ternbusty/takoyaki/commit/c26a50a60a12c280e143d13f0ba82a7af5b5521d))
* **start:** surface spec-load errors and add poststart-hook debug log ([04bde1b](https://github.com/ternbusty/takoyaki/commit/04bde1b8ded4368e8518cb6a65cf893f079798f1))


### ♻️ Code Refactoring

* rename package from io.github.ternbusty.gcr to com.ternbusty.gcr ([408141a](https://github.com/ternbusty/takoyaki/commit/408141a51a0dbc00e5c595dbeb93124db708689f))
* rename project to takoyaki ([00c9961](https://github.com/ternbusty/takoyaki/commit/00c9961cc9d545c7b6767704d40de898c2625f57))
* **test:** adopt youki-style Syscalls trait + RecordingSyscalls fake ([59adf4a](https://github.com/ternbusty/takoyaki/commit/59adf4a75eabd0ecdce7a5e94ba60e2dea274c60))
