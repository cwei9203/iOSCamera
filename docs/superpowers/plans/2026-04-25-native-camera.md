# NativeCamera iOS 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一款复刻 iOS 原生相机 UI 与交互的第三方相机 App，核心差异是进程存活时参数（焦段/曝光/AF-AE Lock）在锁屏/切后台后自动恢复，冷启动时从 UserDefaults 读取上次偏好。

**Architecture:** SwiftUI（视图层）+ CameraSession ObservableObject（ViewModel）+ AVFoundation（硬件层）。四层结构：View → CameraSession → DeviceManager/SettingsStore/CaptureEngine → AVFoundation。所有 AVCaptureSession 操作在专用串行队列执行，@Published 属性驱动 UI 刷新。

**Tech Stack:** Swift 5.9、SwiftUI、AVFoundation、PhotoKit、UserDefaults、Xcode 15+、iOS 16.0+、iPhone 13 Pro+（三摄）

---

## 文件结构

```
NativeCamera/
├── NativeCameraApp.swift
├── Core/
│   ├── CameraSession.swift        # 核心 ViewModel，AVCaptureSession 生命周期
│   ├── DeviceManager.swift        # 三摄枚举与焦段映射
│   ├── SettingsStore.swift        # UserDefaults 持久化
│   ├── CaptureEngine.swift        # 拍照输出与相册保存
│   └── PhotoCaptureDelegate.swift # AVCapturePhotoCaptureDelegate
├── Views/
│   ├── CameraView.swift           # 主视图（手势 + ZStack 布局）
│   ├── CameraPreviewView.swift    # UIViewRepresentable 包装 AVPreviewLayer
│   ├── TopToolbarView.swift       # 闪光灯/实况/更多按钮
│   ├── BottomControlsView.swift   # 快门/翻转/缩略图/焦段/模式
│   ├── FocusBoxView.swift         # 对焦框与 AE/AF Lock 动画
│   ├── ExposureSliderView.swift   # 曝光补偿竖向滑条
│   └── ZoomPickerView.swift       # 0.5× 1× 2× 3× 焦段选择器
├── Models/
│   ├── CaptureMode.swift          # enum photo/video/portrait
│   └── LensType.swift             # enum ultrawide/main/telephoto
├── Extensions/
│   ├── Comparable+Clamped.swift   # clamped(to:) 扩展
│   └── AVCaptureDevice+Ext.swift  # 便利方法
└── Resources/
    └── Info.plist
```

---

## Task 1：创建 Xcode 项目与基础工程结构

**Files:**
- Create: `NativeCamera.xcodeproj`（通过 Xcode 创建）
- Create: `NativeCamera/NativeCameraApp.swift`
- Create: `NativeCamera/Resources/Info.plist`

- [ ] **Step 1: 在 Xcode 中创建新项目**

打开 Xcode → File → New → Project → iOS App
- Product Name: `NativeCamera`
- Interface: SwiftUI
- Language: Swift
- Bundle Identifier: `com.example.nativecamera`
- Minimum Deployment: iOS 16.0

- [ ] **Step 2: 配置 Info.plist 权限**

在 Info.plist 中添加以下 Key：

```xml
<key>NSCameraUsageDescription</key>
<string>需要访问相机以拍摄照片和视频</string>
<key>NSMicrophoneUsageDescription</key>
<string>需要访问麦克风以录制视频</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>需要访问相册以保存照片</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>需要访问相册以显示最近拍摄的缩略图</string>
```

- [ ] **Step 3: 创建工程目录结构**

在 Xcode 中创建如下 Group（对应文件系统目录）：
`Core/`、`Views/`、`Models/`、`Extensions/`、`Resources/`

- [ ] **Step 4: 验证项目能构建**

Cmd+B，确认无编译错误。

- [ ] **Step 5: 初始提交**

```bash
git init
git add .
git commit -m "feat: 初始化 NativeCamera Xcode 项目"
```

---

## Task 2：Models 层 — LensType 和 CaptureMode

**Files:**
- Create: `NativeCamera/Models/LensType.swift`
- Create: `NativeCamera/Models/CaptureMode.swift`

- [ ] **Step 1: 创建 LensType.swift**

```swift
// LensType.swift
import Foundation

enum LensType: String, CaseIterable {
    case ultrawide = "ultrawide"  // 0.5×
    case main      = "main"       // 1×
    case telephoto = "telephoto"  // 3×
}
```

- [ ] **Step 2: 创建 CaptureMode.swift**

```swift
// CaptureMode.swift
import Foundation

enum CaptureMode: String, CaseIterable {
    case video    = "video"
    case photo    = "photo"
    case portrait = "portrait"
}
```

- [ ] **Step 3: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Models/
git commit -m "feat: 添加 LensType 和 CaptureMode 枚举"
```

---

## Task 3：Extensions — Comparable+Clamped

**Files:**
- Create: `NativeCamera/Extensions/Comparable+Clamped.swift`
- Create: `NativeCamera/Extensions/AVCaptureDevice+Ext.swift`

- [ ] **Step 1: 创建 Comparable+Clamped.swift**

```swift
// Comparable+Clamped.swift
import Foundation

extension Comparable {
    func clamped(to range: ClosedRange<Self>) -> Self {
        min(max(self, range.lowerBound), range.upperBound)
    }
}
```

- [ ] **Step 2: 创建 AVCaptureDevice+Ext.swift**

```swift
// AVCaptureDevice+Ext.swift
import AVFoundation

extension AVCaptureDevice {
    func safeSetZoom(_ factor: CGFloat) {
        let clamped = factor.clamped(
            to: minAvailableVideoZoomFactor...activeFormat.videoMaxZoomFactor
        )
        try? lockForConfiguration()
        videoZoomFactor = clamped
        unlockForConfiguration()
    }
}
```

- [ ] **Step 3: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Extensions/
git commit -m "feat: 添加 Comparable clamped 和 AVCaptureDevice 便利扩展"
```

---

## Task 4：SettingsStore — UserDefaults 持久化

**Files:**
- Create: `NativeCamera/Core/SettingsStore.swift`

- [ ] **Step 1: 创建 SettingsStore.swift**

```swift
// SettingsStore.swift
import Foundation
import AVFoundation

final class SettingsStore {
    static let shared = SettingsStore()
    private let ud = UserDefaults.standard

    var zoomFactor: CGFloat {
        get { CGFloat(ud.float(forKey: "nc_zoom").nonZero ?? 1.0) }
        set { ud.set(Float(newValue), forKey: "nc_zoom") }
    }

    var exposureBias: Float {
        get { ud.float(forKey: "nc_exposure") }
        set { ud.set(newValue, forKey: "nc_exposure") }
    }

    var preferredLens: LensType {
        get { LensType(rawValue: ud.string(forKey: "nc_lens") ?? "") ?? .main }
        set { ud.set(newValue.rawValue, forKey: "nc_lens") }
    }

    var flashMode: AVCaptureDevice.FlashMode {
        get { AVCaptureDevice.FlashMode(rawValue: ud.integer(forKey: "nc_flash")) ?? .auto }
        set { ud.set(newValue.rawValue, forKey: "nc_flash") }
    }

    var livePhotoEnabled: Bool {
        get { ud.bool(forKey: "nc_live") }
        set { ud.set(newValue, forKey: "nc_live") }
    }

    var captureMode: CaptureMode {
        get { CaptureMode(rawValue: ud.string(forKey: "nc_mode") ?? "") ?? .photo }
        set { ud.set(newValue.rawValue, forKey: "nc_mode") }
    }
}

private extension Float {
    var nonZero: Float? { self == 0 ? nil : self }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/SettingsStore.swift
git commit -m "feat: 添加 SettingsStore UserDefaults 持久化层"
```

---

## Task 5：DeviceManager — 三摄枚举与焦段映射

**Files:**
- Create: `NativeCamera/Core/DeviceManager.swift`

- [ ] **Step 1: 创建 DeviceManager.swift**

```swift
// DeviceManager.swift
import AVFoundation

final class DeviceManager {
    private(set) var ultrawide: AVCaptureDevice?
    private(set) var main: AVCaptureDevice?
    private(set) var telephoto: AVCaptureDevice?

    init() {
        let session = AVCaptureDevice.DiscoverySession(
            deviceTypes: [
                .builtInUltraWideCamera,
                .builtInWideAngleCamera,
                .builtInTelephotoCamera
            ],
            mediaType: .video,
            position: .back
        )
        for d in session.devices {
            switch d.deviceType {
            case .builtInUltraWideCamera: ultrawide = d
            case .builtInWideAngleCamera:  main      = d
            case .builtInTelephotoCamera:  telephoto = d
            default: break
            }
        }
    }

    func device(for lens: LensType) -> AVCaptureDevice? {
        switch lens {
        case .ultrawide: return ultrawide
        case .main:      return main
        case .telephoto: return telephoto
        }
    }

    /// 将用户感知焦段 (0.5–15) 映射到物理镜头 + 内部 videoZoomFactor
    func resolve(userZoom: CGFloat) -> (device: AVCaptureDevice, factor: CGFloat)? {
        switch userZoom {
        case ..<0.65:
            guard let d = ultrawide else { return nil }
            let internalFactor = (userZoom / 0.5).clamped(
                to: d.minAvailableVideoZoomFactor...d.activeFormat.videoMaxZoomFactor
            )
            return (d, internalFactor)
        case 0.65..<2.6:
            guard let d = main else { return nil }
            return (d, userZoom.clamped(to: 1...d.activeFormat.videoMaxZoomFactor))
        default:
            guard let d = telephoto else {
                guard let m = main else { return nil }
                return (m, userZoom.clamped(to: 1...m.activeFormat.videoMaxZoomFactor))
            }
            let base: CGFloat = 3.0
            return (d, (userZoom / base).clamped(
                to: d.minAvailableVideoZoomFactor...d.activeFormat.videoMaxZoomFactor
            ))
        }
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/DeviceManager.swift
git commit -m "feat: 添加 DeviceManager 三摄枚举与焦段映射"
```

---

## Task 6：PhotoCaptureDelegate — 照片捕获回调

**Files:**
- Create: `NativeCamera/Core/PhotoCaptureDelegate.swift`

- [ ] **Step 1: 创建 PhotoCaptureDelegate.swift**

```swift
// PhotoCaptureDelegate.swift
import AVFoundation
import UIKit

final class PhotoCaptureDelegate: NSObject, AVCapturePhotoCaptureDelegate {
    private let completion: (UIImage) -> Void

    init(completion: @escaping (UIImage) -> Void) {
        self.completion = completion
    }

    func photoOutput(
        _ output: AVCapturePhotoOutput,
        didFinishProcessingPhoto photo: AVCapturePhoto,
        error: Error?
    ) {
        guard error == nil,
              let data = photo.fileDataRepresentation(),
              let image = UIImage(data: data) else { return }
        completion(image)
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/PhotoCaptureDelegate.swift
git commit -m "feat: 添加 PhotoCaptureDelegate 照片捕获回调"
```

---

## Task 7：CameraSession — 核心 ViewModel（基础框架）

**Files:**
- Create: `NativeCamera/Core/CameraSession.swift`

- [ ] **Step 1: 创建 CameraSession.swift 基础结构**

```swift
// CameraSession.swift
import AVFoundation
import Combine
import SwiftUI
import Photos

@MainActor
final class CameraSession: ObservableObject {

    // MARK: - AVFoundation
    let session = AVCaptureSession()
    let deviceManager = DeviceManager()
    private let photoOutput = AVCapturePhotoOutput()
    private var videoInput: AVCaptureDeviceInput?
    private let sessionQueue = DispatchQueue(
        label: "com.nativecamera.session",
        qos: .userInitiated
    )

    // MARK: - Published 状态
    @Published var zoomFactor:   CGFloat = 1.0
    @Published var exposureBias: Float   = 0.0
    @Published var currentLens:  LensType = .main
    @Published var flashMode:    AVCaptureDevice.FlashMode = .auto
    @Published var isRunning:    Bool = false
    @Published var isAFAELocked: Bool = false
    @Published var captureMode:  CaptureMode = .photo
    @Published var showPermissionDenied: Bool = false
    @Published var lastPhoto: UIImage? = nil

    private let store = SettingsStore.shared
    private var activeDelegates: [PhotoCaptureDelegate] = []

    // MARK: - Init（从 UserDefaults 恢复）
    init() {
        zoomFactor   = store.zoomFactor
        exposureBias = store.exposureBias
        currentLens  = store.preferredLens
        flashMode    = store.flashMode
        captureMode  = store.captureMode
    }

    // MARK: - 权限检查
    func checkPermission() async -> Bool {
        switch AVCaptureDevice.authorizationStatus(for: .video) {
        case .authorized:
            return true
        case .notDetermined:
            return await AVCaptureDevice.requestAccess(for: .video)
        case .denied, .restricted:
            showPermissionDenied = true
            return false
        @unknown default:
            return false
        }
    }

    // MARK: - 启动
    func start() async {
        guard await checkPermission() else { return }
        await withCheckedContinuation { cont in
            sessionQueue.async {
                if !self.session.isRunning {
                    self.configureSessionIfNeeded()
                    self.session.startRunning()
                }
                DispatchQueue.main.async {
                    self.isRunning = true
                    self.applyStoredSettings()
                    cont.resume()
                }
            }
        }
    }

    // MARK: - 暂停（进入后台）
    func pause() {
        sessionQueue.async { self.session.stopRunning() }
        isRunning = false
    }

    // MARK: - Session 配置（幂等）
    private var sessionConfigured = false
    private func configureSessionIfNeeded() {
        guard !sessionConfigured else { return }
        sessionConfigured = true
        session.beginConfiguration()
        session.sessionPreset = .photo
        addInput(for: currentLens)
        if session.canAddOutput(photoOutput) {
            session.addOutput(photoOutput)
            photoOutput.maxPhotoQualityPrioritization = .quality
            if photoOutput.isLivePhotoCaptureSupported {
                photoOutput.isLivePhotoCaptureEnabled = store.livePhotoEnabled
            }
        }
        session.commitConfiguration()
    }

    private func addInput(for lens: LensType) {
        guard let device = deviceManager.device(for: lens),
              let input  = try? AVCaptureDeviceInput(device: device),
              session.canAddInput(input) else { return }
        session.addInput(input)
        videoInput = input
    }

    // MARK: - 恢复存储的设置
    private func applyStoredSettings() {
        applyZoom(zoomFactor, persist: false)
        applyExposure(exposureBias, persist: false)
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/CameraSession.swift
git commit -m "feat: 添加 CameraSession 基础框架（启动/暂停/权限）"
```

---

## Task 8：CameraSession — 焦段控制与镜头切换

**Files:**
- Modify: `NativeCamera/Core/CameraSession.swift`（在 `applyStoredSettings` 后追加以下扩展方法）

- [ ] **Step 1: 在 CameraSession.swift 末尾添加焦段控制方法**

在 `CameraSession` 类的最后一个 `}` 之前，添加：

```swift
    // MARK: - 焦段设置（含跨镜头切换）
    func applyZoom(_ factor: CGFloat, persist: Bool = true) {
        guard let (targetDevice, internalFactor) =
                deviceManager.resolve(userZoom: factor) else { return }

        if targetDevice !== videoInput?.device {
            let newLens: LensType
            if targetDevice === deviceManager.ultrawide { newLens = .ultrawide }
            else if targetDevice === deviceManager.telephoto { newLens = .telephoto }
            else { newLens = .main }
            switchPhysicalLens(to: newLens)
        }

        guard let device = videoInput?.device else { return }
        let clamped = internalFactor.clamped(
            to: device.minAvailableVideoZoomFactor...device.activeFormat.videoMaxZoomFactor
        )
        sessionQueue.async {
            try? device.lockForConfiguration()
            device.videoZoomFactor = clamped
            device.unlockForConfiguration()
        }
        zoomFactor = factor
        if persist { store.zoomFactor = factor }
    }

    private func switchPhysicalLens(to lens: LensType) {
        sessionQueue.async {
            self.session.beginConfiguration()
            if let old = self.videoInput { self.session.removeInput(old) }
            self.addInput(for: lens)
            self.session.commitConfiguration()
            DispatchQueue.main.async {
                self.currentLens = lens
                self.store.preferredLens = lens
            }
        }
    }
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/CameraSession.swift
git commit -m "feat: CameraSession 添加焦段控制与物理镜头切换"
```

---

## Task 9：CameraSession — 曝光控制、点击对焦、AF/AE Lock

**Files:**
- Modify: `NativeCamera/Core/CameraSession.swift`

- [ ] **Step 1: 在 CameraSession 类内添加曝光与对焦方法**

在 `switchPhysicalLens` 之后，类的最后一个 `}` 之前，添加：

```swift
    // MARK: - 曝光补偿
    func applyExposure(_ bias: Float, persist: Bool = true) {
        guard let device = videoInput?.device else { return }
        let clamped = bias.clamped(
            to: device.minExposureTargetBias...device.maxExposureTargetBias
        )
        sessionQueue.async {
            try? device.lockForConfiguration()
            device.setExposureTargetBias(clamped, completionHandler: nil)
            device.unlockForConfiguration()
        }
        exposureBias = clamped
        if persist { store.exposureBias = clamped }
    }

    // MARK: - 点击对焦
    func focus(at point: CGPoint, in previewBounds: CGRect) {
        guard let device = videoInput?.device else { return }
        let devicePoint = CGPoint(
            x: point.x / previewBounds.width,
            y: point.y / previewBounds.height
        )
        sessionQueue.async {
            try? device.lockForConfiguration()
            if device.isFocusPointOfInterestSupported {
                device.focusPointOfInterest = devicePoint
                device.focusMode = .autoFocus
            }
            if device.isExposurePointOfInterestSupported {
                device.exposurePointOfInterest = devicePoint
                device.exposureMode = .autoExpose
            }
            device.unlockForConfiguration()
        }
        isAFAELocked = false
    }

    // MARK: - AF/AE Lock
    func lockAFAE(at point: CGPoint, in previewBounds: CGRect) {
        guard let device = videoInput?.device else { return }
        let devicePoint = CGPoint(
            x: point.x / previewBounds.width,
            y: point.y / previewBounds.height
        )
        sessionQueue.async {
            try? device.lockForConfiguration()
            if device.isFocusPointOfInterestSupported {
                device.focusPointOfInterest = devicePoint
                device.focusMode = .locked
            }
            if device.isExposurePointOfInterestSupported {
                device.exposurePointOfInterest = devicePoint
                device.exposureMode = .locked
            }
            device.unlockForConfiguration()
            DispatchQueue.main.async { self.isAFAELocked = true }
        }
    }

    // MARK: - 闪光灯设置
    func cycleFlashMode() {
        let modes: [AVCaptureDevice.FlashMode] = [.auto, .on, .off]
        let idx = (modes.firstIndex(of: flashMode) ?? 0 + 1) % modes.count
        flashMode = modes[idx]
        store.flashMode = flashMode
    }
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Core/CameraSession.swift
git commit -m "feat: CameraSession 添加曝光控制、点击对焦、AF/AE Lock"
```

---

## Task 10：CameraSession — 拍照与保存相册

**Files:**
- Modify: `NativeCamera/Core/CameraSession.swift`

- [ ] **Step 1: 在 CameraSession 类内添加拍照方法**

在 `cycleFlashMode` 之后，类的最后一个 `}` 之前，添加：

```swift
    // MARK: - 拍照
    func capturePhoto() {
        let settings = AVCapturePhotoSettings()
        settings.flashMode = flashMode
        if photoOutput.isLivePhotoCaptureEnabled {
            let url = URL(fileURLWithPath: NSTemporaryDirectory())
                .appendingPathComponent(UUID().uuidString)
                .appendingPathExtension("mov")
            settings.livePhotoMovieFileURL = url
        }
        let delegate = PhotoCaptureDelegate { [weak self] image in
            Task { @MainActor in
                self?.lastPhoto = image
                self?.saveToAlbum(image)
                self?.activeDelegates.removeAll { $0 === self }
            }
        }
        activeDelegates.append(delegate)
        photoOutput.capturePhoto(with: settings, delegate: delegate)
    }

    private func saveToAlbum(_ image: UIImage) {
        PHPhotoLibrary.requestAuthorization(for: .addOnly) { status in
            guard status == .authorized || status == .limited else { return }
            PHPhotoLibrary.shared().performChanges {
                PHAssetChangeRequest.creationRequestForAsset(from: image)
            } completionHandler: { _, _ in }
        }
    }
```

- [ ] **Step 2: 在文件顶部添加 `import Photos`**

确认 `CameraSession.swift` 顶部已有 `import Photos`（Task 7 已包含）。

- [ ] **Step 3: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Core/CameraSession.swift
git commit -m "feat: CameraSession 添加拍照与 PhotoKit 保存功能"
```

---

## Task 11：CameraPreviewView — UIViewRepresentable 预览层

**Files:**
- Create: `NativeCamera/Views/CameraPreviewView.swift`

- [ ] **Step 1: 创建 CameraPreviewView.swift**

```swift
// CameraPreviewView.swift
import SwiftUI
import AVFoundation

struct CameraPreviewView: UIViewRepresentable {
    let session: AVCaptureSession

    func makeUIView(context: Context) -> PreviewUIView {
        let view = PreviewUIView()
        view.videoPreviewLayer.session      = session
        view.videoPreviewLayer.videoGravity = .resizeAspectFill
        view.videoPreviewLayer.connection?.videoOrientation = .portrait
        return view
    }

    func updateUIView(_ uiView: PreviewUIView, context: Context) {}

    class PreviewUIView: UIView {
        override class var layerClass: AnyClass {
            AVCaptureVideoPreviewLayer.self
        }
        var videoPreviewLayer: AVCaptureVideoPreviewLayer {
            layer as! AVCaptureVideoPreviewLayer
        }
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/CameraPreviewView.swift
git commit -m "feat: 添加 CameraPreviewView UIViewRepresentable 预览层"
```

---

## Task 12：FocusBoxView — 对焦框动画

**Files:**
- Create: `NativeCamera/Views/FocusBoxView.swift`

- [ ] **Step 1: 创建 FocusBoxView.swift**

```swift
// FocusBoxView.swift
import SwiftUI

struct FocusBoxView: View {
    let locked: Bool

    @State private var shakeOffset: CGFloat = 0

    var body: some View {
        ZStack {
            // 对焦框
            RoundedRectangle(cornerRadius: 2)
                .stroke(locked ? Color(hex: "#FFCC00") : .white, lineWidth: 1.5)
                .frame(width: 80, height: 80)
                .offset(x: shakeOffset)

            if locked {
                // AE/AF 锁定提示
                Text("自动曝光/自动对焦已锁定")
                    .font(.system(size: 12, weight: .medium))
                    .foregroundColor(Color(hex: "#FFCC00"))
                    .offset(y: -56)
            }
        }
        .onChange(of: locked) { isLocked in
            if isLocked { performShake() }
        }
    }

    private func performShake() {
        withAnimation(.easeInOut(duration: 0.05).repeatCount(4, autoreverses: true)) {
            shakeOffset = 4
        }
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.2) {
            shakeOffset = 0
        }
    }
}

// Color hex 初始化扩展（仅在此文件本地使用）
private extension Color {
    init(hex: String) {
        let hex = hex.trimmingCharacters(in: CharacterSet.alphanumerics.inverted)
        var int: UInt64 = 0
        Scanner(string: hex).scanHexInt64(&int)
        let r = Double((int >> 16) & 0xFF) / 255
        let g = Double((int >> 8) & 0xFF) / 255
        let b = Double(int & 0xFF) / 255
        self.init(red: r, green: g, blue: b)
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/FocusBoxView.swift
git commit -m "feat: 添加 FocusBoxView 对焦框动画与 AE/AF Lock 提示"
```

---

## Task 13：ExposureSliderView — 曝光补偿滑条

**Files:**
- Create: `NativeCamera/Views/ExposureSliderView.swift`

- [ ] **Step 1: 创建 ExposureSliderView.swift**

```swift
// ExposureSliderView.swift
import SwiftUI

struct ExposureSliderView: View {
    @Binding var bias: Float
    let onEditingEnded: () -> Void

    private let range: ClosedRange<Float> = -3.0...3.0

    var body: some View {
        HStack(spacing: 8) {
            Image(systemName: "sun.max.fill")
                .foregroundColor(.yellow)
                .font(.system(size: 18))

            // 竖向滑条（用旋转实现）
            Slider(
                value: $bias,
                in: range,
                step: 0.1
            ) { editing in
                if !editing { onEditingEnded() }
            }
            .rotationEffect(.degrees(-90))
            .frame(width: 20, height: 120)
            .accentColor(.yellow)

            if bias != 0 {
                Text(String(format: "%+.1f", bias))
                    .font(.system(size: 12, weight: .medium, design: .monospaced))
                    .foregroundColor(.yellow)
                    .frame(width: 36)
            }
        }
        .padding(.vertical, 12)
        .padding(.horizontal, 10)
        .background(.ultraThinMaterial)
        .cornerRadius(12)
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/ExposureSliderView.swift
git commit -m "feat: 添加 ExposureSliderView 曝光补偿竖向滑条"
```

---

## Task 14：ZoomPickerView — 焦段选择器

**Files:**
- Create: `NativeCamera/Views/ZoomPickerView.swift`

- [ ] **Step 1: 创建 ZoomPickerView.swift**

```swift
// ZoomPickerView.swift
import SwiftUI

struct ZoomPickerView: View {
    @ObservedObject var camera: CameraSession

    private let levels: [(label: String, zoom: CGFloat)] = [
        ("0.5×", 0.5),
        ("1×",   1.0),
        ("2×",   2.0),
        ("3×",   3.0)
    ]

    var body: some View {
        HStack(spacing: 4) {
            ForEach(levels, id: \.zoom) { item in
                Button {
                    withAnimation(.easeInOut(duration: 0.15)) {
                        camera.applyZoom(item.zoom)
                    }
                } label: {
                    Text(item.label)
                        .font(.system(
                            size: isSelected(item.zoom) ? 16 : 14,
                            weight: isSelected(item.zoom) ? .bold : .regular
                        ))
                        .foregroundColor(isSelected(item.zoom) ? .yellow : .white)
                        .padding(.horizontal, 10)
                        .padding(.vertical, 6)
                        .background(
                            isSelected(item.zoom)
                                ? Color.white.opacity(0.15)
                                : Color.clear
                        )
                        .clipShape(Capsule())
                }
            }
        }
        .padding(.horizontal, 16)
        .padding(.vertical, 6)
        .background(.ultraThinMaterial.opacity(0.8))
        .clipShape(Capsule())
    }

    private func isSelected(_ zoom: CGFloat) -> Bool {
        abs(camera.zoomFactor - zoom) < 0.3
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/ZoomPickerView.swift
git commit -m "feat: 添加 ZoomPickerView 焦段选择器"
```

---

## Task 15：TopToolbarView — 顶部工具栏

**Files:**
- Create: `NativeCamera/Views/TopToolbarView.swift`

- [ ] **Step 1: 创建 TopToolbarView.swift**

```swift
// TopToolbarView.swift
import SwiftUI
import AVFoundation

struct TopToolbarView: View {
    @ObservedObject var camera: CameraSession

    var body: some View {
        HStack(spacing: 20) {
            // 闪光灯
            Button { camera.cycleFlashMode() } label: {
                Image(systemName: flashIconName)
                    .font(.system(size: 22, weight: .light))
                    .foregroundColor(camera.flashMode == .off ? .gray : .white)
                    .frame(width: 44, height: 44)
            }

            // 实况照片
            Button {
                camera.store.livePhotoEnabled.toggle()
                // 触发 UI 刷新（store 非 @Published，手动触发）
                camera.objectWillChange.send()
            } label: {
                Image(systemName: camera.store.livePhotoEnabled
                      ? "livephoto" : "livephoto.slash")
                    .font(.system(size: 22, weight: .light))
                    .foregroundColor(.white)
                    .frame(width: 44, height: 44)
            }

            Spacer()
        }
        .padding(.horizontal, 16)
        .frame(height: 52)
        .background(.ultraThinMaterial.opacity(0.8))
    }

    private var flashIconName: String {
        switch camera.flashMode {
        case .auto: return "bolt.badge.a.fill"
        case .on:   return "bolt.fill"
        case .off:  return "bolt.slash.fill"
        @unknown default: return "bolt.badge.a.fill"
        }
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/TopToolbarView.swift
git commit -m "feat: 添加 TopToolbarView 顶部工具栏（闪光灯/实况）"
```

---

## Task 16：BottomControlsView — 底部控件区

**Files:**
- Create: `NativeCamera/Views/BottomControlsView.swift`

- [ ] **Step 1: 创建 BottomControlsView.swift**

```swift
// BottomControlsView.swift
import SwiftUI

struct BottomControlsView: View {
    @ObservedObject var camera: CameraSession
    let onShutter: () -> Void

    private let modes: [CaptureMode] = [.video, .photo, .portrait]

    var body: some View {
        VStack(spacing: 16) {
            // 主控制行：缩略图 + 快门 + 翻转
            HStack {
                // 最近照片缩略图
                if let img = camera.lastPhoto {
                    Image(uiImage: img)
                        .resizable()
                        .scaledToFill()
                        .frame(width: 52, height: 52)
                        .clipShape(RoundedRectangle(cornerRadius: 8))
                        .overlay(
                            RoundedRectangle(cornerRadius: 8)
                                .stroke(.white.opacity(0.4), lineWidth: 1)
                        )
                } else {
                    RoundedRectangle(cornerRadius: 8)
                        .fill(Color.white.opacity(0.1))
                        .frame(width: 52, height: 52)
                }

                Spacer()

                // 快门按钮
                Button(action: onShutter) {
                    ZStack {
                        Circle()
                            .stroke(.white, lineWidth: 3)
                            .frame(width: 80, height: 80)
                        Circle()
                            .fill(.white)
                            .frame(width: 66, height: 66)
                    }
                }

                Spacer()

                // 翻转按钮（占位，前置摄像头为 Phase 2 扩展）
                Button {} label: {
                    Image(systemName: "camera.rotate")
                        .font(.system(size: 28, weight: .light))
                        .foregroundColor(.white)
                        .frame(width: 52, height: 52)
                }
            }
            .padding(.horizontal, 24)

            // 焦段选择器
            ZoomPickerView(camera: camera)

            // 模式选择器
            HStack(spacing: 24) {
                ForEach(modes, id: \.self) { mode in
                    Button {
                        withAnimation { camera.captureMode = mode }
                        camera.store.captureMode = mode
                    } label: {
                        Text(modeName(mode))
                            .font(.system(
                                size: camera.captureMode == mode ? 14 : 13,
                                weight: camera.captureMode == mode ? .bold : .regular
                            ))
                            .foregroundColor(camera.captureMode == mode ? .white : .gray)
                    }
                }
            }
        }
        .padding(.bottom, 40)
        .padding(.top, 8)
    }

    private func modeName(_ mode: CaptureMode) -> String {
        switch mode {
        case .video:    return "视频"
        case .photo:    return "照片"
        case .portrait: return "人像"
        }
    }
}
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/Views/BottomControlsView.swift
git commit -m "feat: 添加 BottomControlsView 底部控件（快门/翻转/焦段/模式）"
```

---

## Task 17：CameraView — 主视图（手势 + 布局整合）

**Files:**
- Create: `NativeCamera/Views/CameraView.swift`

- [ ] **Step 1: 创建 CameraView.swift**

```swift
// CameraView.swift
import SwiftUI

struct CameraView: View {
    @StateObject private var camera = CameraSession()

    @State private var focusPoint: CGPoint? = nil
    @State private var showFocusBox = false
    @State private var showExposureSlider = false
    @State private var shutterFlash = false

    @GestureState private var pinchBaseZoom: CGFloat = 1.0
    @State private var zoomBeforePinch: CGFloat = 1.0

    var body: some View {
        GeometryReader { geo in
            ZStack {
                Color.black.ignoresSafeArea()

                // 相机预览
                CameraPreviewView(session: camera.session)
                    .ignoresSafeArea()
                    .gesture(tapGesture(in: geo.size))
                    .gesture(longPressGesture)
                    .gesture(pinchGesture)

                // 快门闪光
                if shutterFlash {
                    Color.white.ignoresSafeArea()
                        .transition(.opacity)
                }

                // 对焦框
                if showFocusBox, let pt = focusPoint {
                    FocusBoxView(locked: camera.isAFAELocked)
                        .position(pt)
                        .animation(.easeOut(duration: 0.2), value: showFocusBox)
                }

                // 曝光滑条（对焦后显示在对焦点右侧）
                if showExposureSlider {
                    HStack {
                        Spacer()
                        ExposureSliderView(bias: $camera.exposureBias) {
                            camera.store.exposureBias = camera.exposureBias
                        }
                        .padding(.trailing, 16)
                    }
                    .transition(.move(edge: .trailing))
                    .frame(maxHeight: .infinity)
                }

                VStack(spacing: 0) {
                    TopToolbarView(camera: camera)
                    Spacer()
                    BottomControlsView(camera: camera) {
                        triggerShutter()
                    }
                }
            }
        }
        .task { await camera.start() }
        .onReceive(
            NotificationCenter.default.publisher(
                for: UIApplication.willResignActiveNotification
            )
        ) { _ in camera.pause() }
        .onReceive(
            NotificationCenter.default.publisher(
                for: UIApplication.didBecomeActiveNotification
            )
        ) { _ in Task { await camera.start() } }
        .preferredColorScheme(.dark)
        .statusBarHidden(true)
        .ignoresSafeArea()
        .overlay {
            if camera.showPermissionDenied {
                PermissionDeniedView()
            }
        }
    }

    // MARK: - 手势

    func tapGesture(in size: CGSize) -> some Gesture {
        SpatialTapGesture()
            .onEnded { event in
                focusPoint = event.location
                withAnimation(.easeOut(duration: 0.2)) {
                    showFocusBox = true
                    showExposureSlider = true
                }
                camera.focus(at: event.location, in: CGRect(origin: .zero, size: size))
                DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
                    withAnimation { showFocusBox = false }
                }
            }
    }

    var longPressGesture: some Gesture {
        LongPressGesture(minimumDuration: 0.8)
            .onEnded { _ in
                if let pt = focusPoint {
                    let size = UIScreen.main.bounds.size
                    camera.lockAFAE(at: pt, in: CGRect(origin: .zero, size: size))
                }
            }
    }

    var pinchGesture: some Gesture {
        MagnificationGesture()
            .onChanged { scale in
                camera.applyZoom(zoomBeforePinch * scale, persist: false)
            }
            .onEnded { scale in
                let newZoom = (zoomBeforePinch * scale).clamped(to: 0.5...15.0)
                camera.applyZoom(newZoom, persist: true)
                zoomBeforePinch = newZoom
            }
    }

    // MARK: - 快门

    private func triggerShutter() {
        camera.capturePhoto()
        withAnimation(.easeInOut(duration: 0.1)) { shutterFlash = true }
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.1) {
            withAnimation { shutterFlash = false }
        }
    }
}
```

- [ ] **Step 2: 创建 PermissionDeniedView（占位）**

在同一文件末尾（类外部）添加：

```swift
private struct PermissionDeniedView: View {
    var body: some View {
        ZStack {
            Color.black.ignoresSafeArea()
            VStack(spacing: 16) {
                Image(systemName: "camera.slash")
                    .font(.system(size: 60))
                    .foregroundColor(.gray)
                Text("需要相机权限")
                    .font(.title2)
                    .foregroundColor(.white)
                Text("请在"设置 → 隐私 → 相机"中允许访问")
                    .font(.body)
                    .foregroundColor(.gray)
                    .multilineTextAlignment(.center)
                Button("打开设置") {
                    if let url = URL(string: UIApplication.openSettingsURLString) {
                        UIApplication.shared.open(url)
                    }
                }
                .buttonStyle(.bordered)
                .tint(.yellow)
            }
            .padding()
        }
    }
}
```

- [ ] **Step 3: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Views/CameraView.swift
git commit -m "feat: 添加 CameraView 主视图（手势/布局/前后台切换）"
```

---

## Task 18：NativeCameraApp.swift — App 入口

**Files:**
- Modify: `NativeCamera/NativeCameraApp.swift`

- [ ] **Step 1: 修改 NativeCameraApp.swift**

将自动生成的内容替换为：

```swift
// NativeCameraApp.swift
import SwiftUI

@main
struct NativeCameraApp: App {
    var body: some Scene {
        WindowGroup {
            CameraView()
        }
    }
}
```

- [ ] **Step 2: 验证完整构建**

Cmd+B，确认零错误零警告（允许 AVFoundation 在模拟器上的相机不可用警告）。

- [ ] **Step 3: 提交**

```bash
git add NativeCamera/NativeCameraApp.swift
git commit -m "feat: 接入 CameraView 作为 App 入口"
```

---

## Task 19：真机验证与边缘场景处理

**Files:**
- Modify: `NativeCamera/Core/CameraSession.swift`（AVCaptureSession 中断通知）

- [ ] **Step 1: 在 CameraSession 中注册中断通知**

在 `init()` 末尾追加：

```swift
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(sessionWasInterrupted),
            name: .AVCaptureSessionWasInterrupted,
            object: session
        )
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(sessionInterruptionEnded),
            name: .AVCaptureSessionInterruptionEnded,
            object: session
        )
```

在类内添加对应 `@objc` 方法：

```swift
    @objc private func sessionWasInterrupted(_ notification: Notification) {
        DispatchQueue.main.async { self.isRunning = false }
    }

    @objc private func sessionInterruptionEnded(_ notification: Notification) {
        Task { await self.start() }
    }
```

- [ ] **Step 2: 在真机（iPhone 13 Pro 或以上）上 Run**

- 验证预览正常启动
- 锁屏后解锁，检查焦段与曝光与锁屏前一致
- 切换到其他 App 再返回，检查参数未重置
- 模拟电话来电（开启 VoIP 测试），确认恢复正常

- [ ] **Step 3: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Core/CameraSession.swift
git commit -m "feat: 注册 AVCaptureSession 中断通知，处理电话来电等场景"
```

---

## Task 20：Pinch 手势优化与焦段写入时机修正

**Files:**
- Modify: `NativeCamera/Views/CameraView.swift`

- [ ] **Step 1: 修正 pinchGesture 在 CameraView 中的基准值记录**

将 `CameraView` 中的 `.task { await camera.start() }` 之后，加入：

```swift
        .onAppear {
            zoomBeforePinch = camera.zoomFactor
        }
        .onChange(of: camera.zoomFactor) { newValue in
            // 非 pinch 期间（如点击档位）同步基准值
            if !isPinching { zoomBeforePinch = newValue }
        }
```

在 `CameraView` 中追加状态变量：

```swift
    @State private var isPinching = false
```

修改 `pinchGesture`：

```swift
    var pinchGesture: some Gesture {
        MagnificationGesture()
            .onChanged { scale in
                isPinching = true
                camera.applyZoom(zoomBeforePinch * scale, persist: false)
            }
            .onEnded { scale in
                isPinching = false
                let newZoom = (zoomBeforePinch * scale).clamped(to: 0.5...15.0)
                camera.applyZoom(newZoom, persist: true)
                zoomBeforePinch = newZoom
            }
    }
```

- [ ] **Step 2: 验证编译**

Cmd+B，确认无编译错误。

- [ ] **Step 3: 在真机上连续 Pinch 从 0.5× 到 3×**

- 验证物理镜头切换流畅（含短暂模糊过渡）
- 验证松手后焦段值已写入 UserDefaults（杀掉 App 重启检查）

- [ ] **Step 4: 提交**

```bash
git add NativeCamera/Views/CameraView.swift
git commit -m "fix: 修正 Pinch 基准值同步，手势结束才写入 UserDefaults"
```

---

## 自检清单

### Spec 覆盖验证

| 需求 | 任务 |
|------|------|
| 进程存活时参数锁屏恢复 | Task 7（applyStoredSettings）+ Task 17（前后台通知）|
| 冷启动从 UserDefaults 恢复 | Task 4（SettingsStore）+ Task 7（init）|
| 三摄无缝切换 | Task 5（DeviceManager）+ Task 8（switchPhysicalLens）|
| Pinch-to-zoom | Task 20（CameraView pinchGesture）|
| 点击对焦 | Task 9（focus）+ Task 17（tapGesture）|
| AF/AE Lock 长按 | Task 9（lockAFAE）+ Task 17（longPressGesture）|
| 曝光补偿滑条 | Task 13（ExposureSliderView）+ Task 17（showExposureSlider）|
| 对焦框动画 | Task 12（FocusBoxView）|
| 焦段选择器 | Task 14（ZoomPickerView）|
| 顶部工具栏（闪光灯/实况）| Task 15（TopToolbarView）|
| 快门拍照 + 保存相册 | Task 10（capturePhoto/saveToAlbum）|
| 电话来电恢复 | Task 19（中断通知）|
| 权限被拒引导 | Task 7（checkPermission）+ Task 17（PermissionDeniedView）|
| Info.plist 四项权限 | Task 1（Step 2）|

### 类型一致性检查

- `LensType` 在 Task 2 定义，Task 5、7、8 使用 — 一致
- `CaptureMode` 在 Task 2 定义，Task 4、7、16 使用 — 一致
- `clamped(to:)` 在 Task 3 定义，Task 5、8、9、17 使用 — 一致
- `PhotoCaptureDelegate` 在 Task 6 定义，Task 10 使用 — 一致
- `SettingsStore.shared` 在 Task 4 定义，Task 7 的 `store` 属性引用 — 一致
