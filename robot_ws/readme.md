## Build and Source

```
colcon build --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON && source install/setup.bash
```


## Execution order

### Run rviz2

```
rviz2
```

Fixed Frame: `ubicoders_svo`

### Run SVO

```
ros2 run ubicoders_svo ubicoders_svo
```

### Run Datafeeder

Choose one of the three dataset publishers below. All publish to the same topics:
- `/stereo/image_left`
- `/stereo/image_right`

---

## KITTI Dataset Publisher

Default dataset root: `/home/ubuntu/KITTI/odom/dataset`
Default sequence: `00` | Default rate: `10 Hz` | Format: BGR8

**Default (sequence 00):**
```
ros2 run kitti_image_publisher kitti_image_publisher_node
```

**Specify a sequence (e.g. 05):**
```
ros2 run kitti_image_publisher kitti_image_publisher_node 07
```

**Custom dataset path and rate:**
```
ros2 run kitti_image_publisher kitti_image_publisher_node --ros-args \
  -p dataset_root:=/data/KITTI/odom/dataset \
  -p sequence:=07 \
  -p publish_rate:=20.0
```

**Loop a sequence:**
```
ros2 run kitti_image_publisher kitti_image_publisher_node --ros-args -p sequence:=00 -p repeat:=true
```

**Expected dataset layout:**
```
/home/ubuntu/KITTI/odom/dataset/sequences/
├── 00/
│   ├── image_0/   ← left camera
│   └── image_1/   ← right camera
├── 01/
└── ...
```

---

## EuRoC Dataset Publisher

Default dataset root: `/home/ubuntu/euroc`
Default sequence: `MH_01_easy` | Default rate: `20 Hz` | Format: MONO8 (rectified)

Automatically reads `sensor.yaml` calibration files and applies stereo rectification.

**Default (MH_01_easy):**
```
ros2 run euroc_image_publisher euroc_image_publisher_node
```

**Using short sequence codes:**
```
ros2 run euroc_image_publisher euroc_image_publisher_node m1
ros2 run euroc_image_publisher euroc_image_publisher_node m2
ros2 run euroc_image_publisher euroc_image_publisher_node v1
ros2 run euroc_image_publisher euroc_image_publisher_node v2
```

**Short code reference:**

| Code | Sequence |
|------|----------|
| `m1` | MH_01_easy |
| `m2` | MH_02_easy |
| `m3` | MH_03_medium |
| `m4` | MH_04_difficult |
| `m5` | MH_05_difficult |
| `v1` | V1_01_easy |
| `v1_02` | V1_02_medium |
| `v1_03` | V1_03_difficult |
| `v2` | V2_01_easy |
| `v2_02` | V2_02_medium |

**Full sequence name:**
```
ros2 run euroc_image_publisher euroc_image_publisher_node --ros-args -p sequence:=V1_01_easy
```

**Custom dataset path:**
```
ros2 run euroc_image_publisher euroc_image_publisher_node --ros-args \
  -p dataset_root:=/data/euroc \
  -p sequence:=MH_03_medium \
  -p publish_rate:=10.0
```

**Expected dataset layout:**
```
/home/ubuntu/euroc/MH_01_easy/mav0/
├── cam0/
│   ├── sensor.yaml
│   └── data/*.png
└── cam1/
    ├── sensor.yaml
    └── data/*.png
```

---

## Custom Dataset Publisher

Default dataset root: `/home/ubuntu/custom_vo/mckimway`
Default sequence: `seq0` | Default rate: `10 Hz` | Format: BGR8

**Default (seq0):**
```
ros2 run customdata_publisher customdata_publisher_node
```

**Sequence 1:**
```
ros2 run customdata_publisher customdata_publisher_node 1
```

**Via launch file:**
```
ros2 launch customdata_publisher customdata_launch.py
ros2 launch customdata_publisher customdata_launch.py sequence:=1
```

**Custom path, rate, and start index:**
```
ros2 run customdata_publisher customdata_publisher_node --ros-args \
  -p dataset_root:=/data/my_dataset \
  -p sequence:=seq0 \
  -p publish_rate:=5.0 \
  -p start_index:=100
```

**Loop a sequence:**
```
ros2 run customdata_publisher customdata_publisher_node --ros-args -p repeat:=true
```

**Expected dataset layout:**
```
/home/ubuntu/custom_vo/mckimway/
├── seq0/
│   ├── left/*.png
│   └── right/*.png
└── seq1/
    ├── left/*.png
    └── right/*.png
```

Left/right folder names can be overridden with `-p left_folder:=<name> -p right_folder:=<name>`.
