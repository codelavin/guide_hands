# AI 手势识别设计参考 / AI Gesture Recognition Design Reference

## 背景：AI 时代的极简交互 / Background: Minimal Interaction in the AI Era

In the AI era, MR (Mixed Reality) immerses users in content where screens, mice and keyboards no longer exist. The fewer gestures a user has to learn, the more fluently the system responds. Simple, low-count hand poses reduce cognitive load, speed up recognition, and keep the experience flowing - one hand, a few fingers, instant control.

This reference introduces exactly **two gestures**, each mapping to one clear interaction concept: **spatial coordinates** and **angles with 100% operation within 90°**.

---

## 手势一：空间坐标 / Gesture One: Spatial Coordinates

![guide_hands_01](guide_hands_01_xyz.png)

A single hand forms a natural **3-axis coordinate system**:

| Finger | Axis | Color |
|--------|------|-------|
| Thumb (大拇指) | **Z** axis | Blue |
| Index finger (食指) | **Y** axis | Green |
| Middle finger (中指) | **X** axis | Red |

**Why it works:** three fingers already encode full 3D space. The AI reads the hand as an origin plus three directions, so users can point, place, drag and rotate objects in MR without any controller - the gesture *is* the coordinate frame.

---

## 手势二：角度与 90 度内百分百操作 / Gesture Two: Angles & 100% Operation within 90°

![guide_hands_02](guide_hands_02_xy.png)

A second hand pose maps to the **first quadrant** of a plane coordinate system:

| Finger | Direction | Angle |
|--------|-----------|-------|
| Ring finger (无名指) | **X** axis (horizontal) | **0°** |
| Middle finger (中指) | Diagonal | **45°** |
| Index finger (食指) | **Y** axis (vertical) | **90°** |

**Why it works:** the fan between 0° and 90° covers every angle in between. Any direction the user raises a finger to is a valid input - the AI resolves it to a definite command, giving **100% operability inside 90°**. No dead zones, no ambiguous zones: one sweep of the hand selects, aims, or navigates with full coverage.

---

## 小结 / Summary

- **Gesture One → Spatial Coordinates:** three fingers = X / Y / Z, full 3D control from one hand.
- **Gesture Two → Angles within 90°:** 0°–90° fan = 100% directional coverage, zero dead zones.

Simple poses. Complete control. That is the gesture layer of AI-era MR.
