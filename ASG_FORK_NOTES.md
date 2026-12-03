# ASG fork 说明（DiligentCore）

**用途**：本项目（[ASG](https://github.com/Hash-Wen/ASG)）不依赖 Diligent Engine 的预编译 install 产物，
改为**从本 fork 源码构建**，以便 CI 可复现、外部用户零门槛。

**基线**：`DiligentGraphics/DiligentCore` @ `2c81c11`（2026-11-07，fork 时的上游 master）。

---

## 我们的改动（只有这些）

### 1. `ThirdParty/CMakeLists.txt`：abseil-cpp 改为条件加载

**原**（165~166 行）：

```cmake
add_subdirectory(abseil-cpp EXCLUDE_FROM_ALL)
set_directory_root_folder("abseil-cpp" "DiligentCore/ThirdParty")
```

**改后**：

```cmake
if (DILIGENT_BUILD_TESTS)
    add_subdirectory(abseil-cpp EXCLUDE_FROM_ALL)
    set_directory_root_folder("abseil-cpp" "DiligentCore/ThirdParty")
endif()
```

**为什么**：

- abseil **只被 `ThirdParty/googletest` 使用**（`Graphics/` 下 0 处 `absl::` 引用）
- 在 vcpkg toolchain 下，abseil 的 `absl_cc_library` 走 vcpkg 重定义的 `add_library`
  （`vcpkg.cmake:684`）⇒ **generate 阶段硬失败**：`Target "absl_strings" links to itself`
- 试过无效的绕过：`VCPKG_APPLOCAL_DEPS=OFF` / 覆盖 `add_library` / 不用 toolchain
- **根因**：`add_subdirectory` 是**无条件**的 —— 即使 `DILIGENT_BUILD_TESTS=OFF` 也会加载
- 对照：同文件的 `dawn` 有 `if (WEBGPU_SUPPORTED)` 条件，**abseil 漏了**（上游的疏漏）

### 2.（可选）裁剪后端

CLI 传入即可，不需要改文件：

```
-DDILIGENT_BUILD_TESTS=OFF
-DDILIGENT_BUILD_SAMPLES=OFF
-DWEBGPU_SUPPORTED=ON
-DVULKAN_SUPPORTED=ON
-DOPENGL_SUPPORTED=ON
```

---

## 何时可以删掉这些改动

**当上游把 abseil 的 `add_subdirectory` 条件化之后**（可对照 `dawn` 的写法判断）。

验证方式：直接看 `ThirdParty/CMakeLists.txt` 的 abseil 那行**是否被 `if` 包住**。
（截至 2026-12-03：上游 master `46f44a3`（12-01）**仍未修**。）

删掉后需重新打 tag（`asg-v2`），因为 ASG 的 CI 按 tag 取构建产物。

---

## 同步上游的方式

```bash
git fetch upstream --unshallow     # 首次需要（浅克隆）
git rebase upstream/master         # 把我们的改动重放到新上游
git push origin asg-v1 --force-with-lease
git tag -f asg-v2 && git push origin asg-v2
```

**注意**：同步后**必须重新打 tag**，否则 CI 拿到的还是旧产物。
