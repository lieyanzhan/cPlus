# AGENTS.md

## Cursor Cloud specific instructions

本仓库是基于《视觉SLAM十四讲》(slambook2) 的 **C++ 学习项目**，用 CMake 构建，无服务/数据库/前端，无包管理器。系统库已在快照中装好，无需重复安装。

### 构建与运行
- 根项目：在 `/workspace` 执行 `./build.sh`（内部 `rm -rf build && cmake .. -DCMAKE_BUILD_TYPE=Debug && make -j4`）。
- 当前 `CMakeLists.txt` 里**只有 `leetcode2027` 目标是激活的**，其余 SLAM 示例的 `add_executable`/`target_link_libraries` 均被注释掉；但配置阶段仍 `find_package(OpenCV/Sophus/glog/Pangolin/Ceres/g2o/Eigen3 REQUIRED)`，所以这些库必须存在才能配置成功。
- 运行：`./build/leetcode2027`。
- 子项目：`/workspace/leetcode` 单独构建（`cmake -B build && cmake --build build`，产物 `Find_the_Odd_Integer`）。

### 关键环境约定（非显而易见）
- 系统默认 `c++`/`cc` 原本指向 clang-18，而 clang 链接报 `cannot find -lstdc++`。已用 `update-alternatives` 将 `c++`/`cc` 切到 `g++-13`/`gcc-13`，`build.sh`（裸 `cmake`，不显式指定编译器）依赖这一点。
- `g2o`、`Sophus`(1.22.10)、`Pangolin`(v0.9.1) 由源码装到 `/usr/local`。apt 的 `libg2o-dev` **不提供 `g2oConfig.cmake`**，因此 `find_package(g2o)` 必须依赖源码版 g2o。
- Sophus 须用 `1.22.10` 这类稳定 tag；master/新版头文件 `so3.hpp` 存在编译错误（`theta_o` 笔误），会导致使用 Sophus 的源文件编译失败。

### 运行被注释的 SLAM 示例
这些目标在 `CMakeLists.txt` 中被注释，不改仓库的前提下可直接用 g++ 单文件编译运行，例如：
- 纯终端输出（无显示即可跑）：`eigenGeometry.cpp`、`useSophus.cpp`(`-lfmt -DSOPHUS_USE_BASIC_LOGGING`)、`gaussNewton.cpp`(OpenCV)、`ceresCurveFitting.cpp`(`-lceres -lglog`)。
- 依赖 Pangolin 的 `plotTrajectory.cpp`、`trajectoryError.cpp` 需要 GUI/显示器，云端无头环境无法弹窗。
