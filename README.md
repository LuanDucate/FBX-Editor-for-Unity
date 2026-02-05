# FBX Editor for Unity

<p align="center">
  <img src="https://img.shields.io/badge/Unity-2019.4%2B-blue.svg" alt="Unity 2019.4+">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License MIT">
  <img src="https://img.shields.io/badge/Platform-Editor%20Only-orange.svg" alt="Editor Only">
</p>

A Unity Editor tool to fix rotation and scale issues when importing FBX files from Blender, 3DS Max, Maya, and other 3D software.

## 🎯 Problem It Solves

When importing FBX files from software like Blender or 3DS Max, models often appear with incorrect rotation (usually X: -90°). This tool provides quick and easy solutions to fix these import issues.

![Before and After](https://user-images.githubusercontent.com/placeholder/fbx-editor-preview.png)

## ✨ Features

- **Quick Fix** - One-click solution for the common X: -90° rotation problem
- **Batch Processing** - Fix multiple FBX files at once
- **Auto Import** - Automatically apply fixes to newly imported FBX files
- **Context Menu** - Right-click options for fast access
- **Presets** - Built-in presets for Blender, 3DS Max, and Maya
- **Scale Adjustment** - Fix scale issues (cm to m conversion)

## 📦 Installation

### Method 1: Manual Installation
1. Download or clone this repository
2. Copy the `Editor` folder into your Unity project's `Assets` folder
3. The tools will appear automatically in `Tools > FBX Editor`

### Method 2: Unity Package
1. Download the `.unitypackage` file from [Releases](../../releases)
2. In Unity, go to `Assets > Import Package > Custom Package`
3. Select the downloaded package and click Import

## 🚀 Quick Start

### Fix a Single FBX (Recommended)
1. Select your FBX file in the Project window
2. **Right-click** > `FBX Editor` > `Quick Fix - Bake Axis Conversion`
3. Done! ✅

### Using the Editor Window
1. Go to `Tools > FBX Editor > Rotation Fixer`
2. Select your FBX file in the Project window
3. Click **"🚀 QUICK FIX: Fix Rotation X: -90 → 0"**

## 🛠️ Available Tools

### 1. Rotation Fixer
**Menu:** `Tools > FBX Editor > Rotation Fixer`

The main window for editing individual FBX files:
- View current import settings
- Adjust rotation with presets or custom values
- Adjust scale
- Create prefabs with applied fixes
- Modify Import Settings directly

### 2. Batch Processor
**Menu:** `Tools > FBX Editor > Batch Processor`

Process multiple FBX files at once:
- Drag and drop FBX files
- Add entire folders
- Apply settings in batch

### 3. Auto Import Settings
**Menu:** `Tools > FBX Editor > Auto Import Settings`

Configure automatic fixes for newly imported FBX files:
- Enable/disable auto-fix
- Set default rotation
- Automatic Bake Axis Conversion

### 4. Context Menu
**Right-click on FBX > FBX Editor**

Quick access functions:
- Quick Fix - Bake Axis Conversion
- Fix Rotation X: -90 → 0
- Reset Import Settings
- Show Import Info

## ⚙️ Important Options

### Bake Axis Conversion
The most important option! When enabled, Unity "bakes" the axis conversion directly into the model's geometry, eliminating strange rotations in the hierarchy.

### Global Scale
Adjusts the model's scale. Useful when models come in too large or too small.

### Use File Scale
Uses the scale defined in the original FBX file.

## 📝 Tips & Best Practices

1. **Blender to Unity:** Use "Bake Axis Conversion" - solves 99% of problems
2. **Models too small:** Set Global Scale to 100
3. **Models too large:** Set Global Scale to 0.01
4. **Backup:** Always keep the original FBX files
5. **Animations:** If your model has animations, ensure they use the same import settings

## 🐛 Common Issues

### Model appears lying down
**Solution:** Enable "Bake Axis Conversion" in Import Settings

### Model too small/large
**Solution:** Adjust "Global Scale" or disable "Use File Scale"

### Animations broken after fix
**Solution:** Animations also need the same import configuration. Re-import the animation clips.

### Fix not applying
**Solution:** Make sure to click "Apply" or use "Reimport FBX" after changing settings

## 📊 Supported Software

| Software | Default Fix | Notes |
|----------|-------------|-------|
| Blender | Bake Axis Conversion | Works perfectly |
| 3DS Max | Bake Axis Conversion | Works perfectly |
| Maya | Usually not needed | Maya uses the same coordinate system as Unity |
| Cinema 4D | Bake Axis Conversion | May need scale adjustment |
| SketchUp | Bake Axis Conversion | May need scale adjustment |

## 🔧 API Reference

If you want to use FBX Editor programmatically:

```csharp
using FBXEditor;

// Get the ModelImporter
ModelImporter importer = AssetImporter.GetAtPath("Assets/MyModel.fbx") as ModelImporter;

// Enable Bake Axis Conversion
importer.bakeAxisConversion = true;

// Apply changes
EditorUtility.SetDirty(importer);
importer.SaveAndReimport();
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

If you have any questions or issues:
- Open an [Issue](../../issues)
- Check existing [Issues](../../issues?q=is%3Aissue) for solutions


---

<p align="center">
  Luan Ducate - 2026
</p>
