# ORB-SLAM3 Instrumentation Verification Report

**Date**: 2026-01-05
**Status**: ✅ **SUCCESSFUL**
**Dataset**: MH_03_medium (EuRoC format, 2700 frames)
**Runtime**: 120 seconds

---

## Verification Results

### 1. kf_stats.csv (Keyframe Decision Logging)
**Source**: `Tracking::NeedNewKeyFrame()` in Tracking.cc
**Purpose**: Log keyframe insertion decision variables for every tracked frame

**Statistics**:
- File size: 77KB
- Total lines: 2,156 (2,155 data rows + 1 header)
- Frames tracked: 55-2209 (2,155 frames)
- Keyframes created: 429 (from map_point_stats.csv)

**CSV Schema**:
```
timestamp,frame_id,nRefMatches,mnMatchesInliers,bLocalMappingIdle,c1a,c1b,c1c,c2,decision
```

**Column Descriptions**:
- `timestamp`: Frame timestamp (nanoseconds)
- `frame_id`: Sequential frame ID
- `nRefMatches`: Number of reference keyframe matches
- `mnMatchesInliers`: Number of inlier matches after pose optimization
- `bLocalMappingIdle`: 1=local mapping idle, 0=busy
- `c1a`: Condition 1a (not enough frames since last relocalization)
- `c1b`: Condition 1b (not enough frames since last keyframe)
- `c1c`: Condition 1c (tracking nearly lost)
- `c2`: Condition 2 (few close points & creating new points allowed)
- `decision`: 1=keyframe inserted, 0=skipped

**Sample Data**:
```
1.40364e+09,55,282,77,0,0,0,0,1,0
1.40364e+09,56,286,72,1,0,1,0,1,1  ← KF inserted (decision=1)
1.40364e+09,57,143,112,1,0,1,0,1,1 ← KF inserted
1.40364e+09,58,209,179,1,0,1,0,1,1 ← KF inserted
1.40364e+09,59,251,226,1,0,1,0,0,0
```

**Key Observations**:
- Keyframe insertion rate: 429/2155 = 19.9% (approx 1 in 5 frames)
- Most keyframes inserted when `c1b=1` AND `c2=1` (sufficient time passed + need more points)
- `bLocalMappingIdle` varies (system alternates between tracking and mapping)

---

### 2. map_point_stats.csv (Triangulation Logging)
**Source**: `LocalMapping::CreateNewMapPoints()` in LocalMapping.cc
**Purpose**: Log triangulation statistics for every created keyframe

**Statistics**:
- File size: 8.4KB
- Total lines: 430 (429 data rows + 1 header)
- Keyframes logged: 0-428 (429 keyframes)

**CSV Schema**:
```
keyframe_id,triangulation_candidates,created_map_points,median_parallax_deg
```

**Column Descriptions**:
- `keyframe_id`: Keyframe ID
- `triangulation_candidates`: Number of feature matches considered for triangulation
- `created_map_points`: Number of 3D points successfully triangulated
- `median_parallax_deg`: Median parallax angle (degrees) between stereo rays

**Sample Data**:
```
0,1821,58,0.29074     ← First keyframe (initialization)
1,1717,4,0.276246
2,801,127,0.427043
3,781,148,0.373253
426,70,68,8.4429
427,102,99,10.0902
428,148,125,9.41803   ← Last keyframe
```

**Key Observations**:
- Triangulation success rate varies:
  - KF 0: 58/1821 = 3.2% (initialization, low parallax)
  - KF 1: 4/1717 = 0.2% (very low, system stabilizing)
  - KF 2: 127/801 = 15.9% (higher parallax)
  - KF 428: 125/148 = 84.5% (very high success rate)
- Median parallax increases over time (0.27° → 9.4°), suggesting better camera motion
- Triangulation success rate correlates with parallax (higher parallax = more successful triangulation)

---

## Instrumentation Implementation Summary

### Files Modified
1. **Tracking.cc** (src/):
   - Added CSV header write in constructor (line ~75)
   - Added per-frame logging in `NeedNewKeyFrame()` (line ~1270)
   - Logs all decision variables before returning

2. **LocalMapping.cc** (src/):
   - Added CSV header write in constructor (line ~45)
   - Added per-keyframe logging in `CreateNewMapPoints()` (line ~653)
   - Logs triangulation candidates, created points, median parallax

### Compile Flags
- **CMake flag**: `-DLOG_KF_STATS` added to `CMAKE_CXX_FLAGS` in `build/CMakeFiles/ORB_SLAM3.dir/flags.make`
- **Manual compilation**: Both .cc files recompiled with explicit `-DLOG_KF_STATS` flag
- **Library**: libORB_SLAM3.so rebuilt with updated object files

### Verification Method
```bash
# Run with environment variables to bypass Pangolin viewer
export DISPLAY=
export PANGOLIN_WINDOW_URI=headless://
export QT_QPA_PLATFORM=offscreen

# Execute mono_euroc on MH_03_medium dataset
./Examples/Monocular/mono_euroc \
    Vocabulary/ORBvoc.txt \
    Examples/Monocular/EuRoC.yaml \
    /home/slam/datasets/MH_03_medium \
    Examples/Monocular/EuRoC_TimeStamps/MH03.txt
```

**Result**: Both CSV files successfully generated in `/home/slam/ORB_SLAM3/`

---

## Next Steps (Future Analysis Tasks)

### Immediate Analysis Tasks
1. **Keyframe density comparison**: Run instrumented ORB-SLAM3 on:
   - TUM fr3_nst Severe (known to fail)
   - EuRoC V1_03 Severe (known to fail)
   - Compare keyframe insertion rates vs. MH_03_medium

2. **Failure analysis**: Identify which conditions (c1a/c1b/c1c/c2) block keyframe insertion in low-light sequences

3. **Triangulation quality**: Analyze parallax distribution in failed vs. successful sequences

### Research Questions to Answer
- **Q1**: Do low-light sequences have lower keyframe density?
  - **Method**: Compare `decision=1` rate across sequences

- **Q2**: What conditions prevent keyframe insertion?
  - **Method**: Count c1a/c1b/c1c/c2 condition failures

- **Q3**: Does low-light reduce triangulation success?
  - **Method**: Compare `created_map_points/triangulation_candidates` ratio

- **Q4**: Is parallax the limiting factor?
  - **Method**: Compare `median_parallax_deg` distributions

---

## Files and Locations

**Instrumentation Results**:
- `/home/slam/ORB_SLAM3/instrumentation_results/kf_stats.csv` (77KB)
- `/home/slam/ORB_SLAM3/instrumentation_results/map_point_stats.csv` (8.4KB)

**Test Logs**:
- `/mnt/nvme_data/tmp/instrumentation_mh03_test.log` (full ORB-SLAM3 output)
- `/mnt/nvme_data/tmp/verify_instrumentation.sh` (test script)

**Modified Source Files**:
- `/home/slam/ORB_SLAM3/src/Tracking.cc` (with #ifdef LOG_KF_STATS)
- `/home/slam/ORB_SLAM3/src/LocalMapping.cc` (with #ifdef LOG_KF_STATS)

**Compiled Binaries**:
- `/home/slam/ORB_SLAM3/lib/libORB_SLAM3.so` (4.9MB, updated 2026-01-05 15:33)
- `/home/slam/ORB_SLAM3/Examples/Monocular/mono_euroc` (102KB, links to updated library)

---

## Conclusion

✅ **Instrumentation successfully verified**. The compiled ORB-SLAM3 library now logs:
1. **Every tracking frame's keyframe decision logic** to `kf_stats.csv`
2. **Every keyframe's triangulation statistics** to `map_point_stats.csv`

The instrumentation is ready for comparative analysis on low-light sequences to identify why SLAM fails in degraded lighting conditions.
