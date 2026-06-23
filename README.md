# g2o_vendor (ROS 2 vendor package)

`g2o_vendor` is a ROS 2 `ament_cmake` vendor package that builds and exports the upstream `g2o` optimization library for downstream SLAM packages.

Downstream packages should use:

- `find_package(g2o_vendor REQUIRED)`
- `target_link_libraries(... g2o::core ...)`

---

## Upstream source

- Original repository: https://github.com/RainerKuemmerle/g2o
- In this workspace, upstream source is vendored at:
  - `src/g2o_vendor/vendor/g2o`

This package keeps ROS integration in `g2o_vendor` while leaving upstream code in `vendor/g2o`.

---

## Workspace layout

```text
src/
  g2o_vendor/
    CMakeLists.txt
    package.xml
    README.md
    vendor/
      g2o/
```

---

## Build and install (colcon)

From workspace root:

```bash
cd /home/tarun/Desktop/new_websit/g2o_ws
colcon build --packages-select g2o_vendor --event-handlers console_direct+
```

Source the workspace overlay after build:

```bash
source /home/tarun/Desktop/new_websit/g2o_ws/install/setup.bash
```

Optional quick check:

```bash
ros2 pkg prefix g2o_vendor
```

---

## Use from another SLAM package

### 1) Add dependency in `package.xml`

```xml
<depend>g2o_vendor</depend>
```

### 2) Use in `CMakeLists.txt`

```cmake
find_package(ament_cmake REQUIRED)
find_package(g2o_vendor REQUIRED)

add_executable(my_slam_node src/my_slam_node.cpp)

target_link_libraries(my_slam_node
  g2o::core
  g2o::stuff
  # Add others as needed, e.g.:
  # g2o::types_slam2d
  # g2o::types_slam3d
  # g2o::solver_eigen
)

ament_target_dependencies(my_slam_node)

install(TARGETS my_slam_node DESTINATION lib/${PROJECT_NAME})
ament_package()
```

### 3) Build your SLAM package

```bash
cd /path/to/your_colcon_ws
source /home/tarun/Desktop/new_websit/g2o_ws/install/setup.bash
colcon build --packages-select my_slam_pkg
```

---

## Typical target mapping

Some common upstream libraries exported as CMake targets:

- `g2o::core`
- `g2o::stuff`
- `g2o::types_slam2d`
- `g2o::types_slam3d`
- `g2o::solver_eigen`
- `g2o::solver_cholmod`
- `g2o::solver_csparse`

Available targets depend on build options and system dependencies.

---

## Notes

- This vendor package exports upstream `g2o` CMake config from the install prefix.
- Downstream packages should depend on `g2o_vendor` (stable ROS entry point), not directly on local source paths.
- If needed, upstream update workflow is: update `vendor/g2o`, rebuild `g2o_vendor`, then rebuild downstream packages.
