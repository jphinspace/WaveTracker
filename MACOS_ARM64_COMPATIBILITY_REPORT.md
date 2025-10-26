# WaveTracker - macOS Tahoe (ARM/M1-Series, 64-bit) Compatibility Report

**Report Date**: October 26, 2025  
**Application**: WaveTracker v1.1.2  
**Target Platform**: macOS Tahoe (ARM64/M1-series architecture, 64-bit)

---

## Executive Summary

WaveTracker is a .NET 8.0-based music tracker application using MonoGame (OpenGL), FFmpeg for audio decoding, and platform-specific audio/MIDI APIs. Currently, the application **DOES NOT RUN** on macOS ARM64 (M1/M2/M3-series) systems due to **FIVE CRITICAL MISSING IMPLEMENTATIONS** for macOS-specific functionality.

This report provides a comprehensive, detailed analysis of every incompatibility and the specific steps required to enable full macOS ARM64 support.

---

## Critical Incompatibilities Summary

| # | Component | Status | Impact | Priority |
|---|-----------|--------|--------|----------|
| 1 | Audio Output (CoreAudio) | ❌ **MISSING** | **CRITICAL** - No sound output | **P0** |
| 2 | MIDI Input (CoreMIDI) | ❌ **MISSING** | **HIGH** - No MIDI keyboard support | **P1** |
| 3 | FFmpeg Architecture Support | ⚠️ **PARTIAL** | **MEDIUM** - Uses x64 binaries | **P1** |
| 4 | File Operations (Open URL) | ❌ **MISSING** | **LOW** - Cannot open help links | **P2** |
| 5 | Build Configuration | ⚠️ **INCOMPLETE** | **MEDIUM** - No ARM64 platform target | **P1** |

---

## Detailed Incompatibility Analysis

### 1. AUDIO OUTPUT - CoreAudio Implementation (CRITICAL - P0)

#### Current State
**Location**: `WaveTracker/Source/Audio/AudioEngine.cs` (lines 77-86)

```csharp
if (OperatingSystem.IsWindows()) {
    audioCtx = new AudioContextWindows();
}
else if (OperatingSystem.IsLinux()) {
    audioCtx = new AudioContextLinux();
}
else if (OperatingSystem.IsMacOS()) {
    throw new NotImplementedException();  // ❌ APPLICATION CRASHES HERE
}
```

**Impact**: The application **immediately crashes on launch** with a `NotImplementedException` when trying to initialize the audio system. This is a **CRITICAL BLOCKER** - the application cannot run at all without audio support.

#### Why This Exists
- Windows implementation uses `winmm.dll` (Windows Multimedia API) via P/Invoke
- Linux implementation uses ALSA (Advanced Linux Sound Architecture) via P/Invoke
- macOS requires CoreAudio framework, which is **completely missing**

#### Implementation Required

##### 1.1 Create macOS Audio Context Class

**File to Create**: `WaveTracker/Source/Audio/AudioContextMacOS.cs`

**Requirements**:
- Implement `IAudioContext` interface (defined in `WaveTracker/Source/Audio/IAudioContext.cs`)
- Use CoreAudio framework via P/Invoke to native macOS APIs
- Support the following interface methods:
  - `bool Open(AudioDevice device)` - Open audio output device
  - `List<AudioDevice> EnumerateAudioDevices()` - List available audio devices
  - `bool SetSampleRate(int sampleRate)` - Configure sample rate (11025, 22050, 44100, 48000, 96000 Hz)
  - `void SetLatency(int latency)` - Configure audio latency in milliseconds
  - `void Write(float[] buffer)` - Write stereo float samples (interleaved L/R)
  - `void Close()` - Close audio device

**Architecture Details**:
- Input buffer format: `float[]` array with interleaved stereo samples (L, R, L, R, ...)
- Sample rate: User-configurable (default 48000 Hz)
- Latency: User-configurable (default 100ms)
- Bit depth: 32-bit float (native CoreAudio format)
- Channels: 2 (stereo)

##### 1.2 Create CoreAudio Interop Layer

**File to Create**: `WaveTracker/Source/Audio/Interop/CoreAudio.cs`

**Requirements**:
- P/Invoke declarations for CoreAudio C APIs
- Framework: `AudioToolbox.framework` and `CoreAudio.framework`
- Library path: Use `DllImport` with `/System/Library/Frameworks/CoreAudio.framework/CoreAudio`

**Minimum Required APIs**:
```csharp
// Audio Queue Services (recommended approach for output)
[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueNewOutput(
    ref AudioStreamBasicDescription inFormat,
    AudioQueueOutputCallback inCallbackProc,
    IntPtr inUserData,
    IntPtr inCallbackRunLoop,
    IntPtr inCallbackRunLoopMode,
    uint inFlags,
    out IntPtr outAQ);

[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueAllocateBuffer(
    IntPtr inAQ,
    uint inBufferByteSize,
    out IntPtr outBuffer);

[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueEnqueueBuffer(
    IntPtr inAQ,
    IntPtr inBuffer,
    uint inNumPacketDescs,
    IntPtr inPacketDescs);

[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueStart(IntPtr inAQ, IntPtr inStartTime);

[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueStop(IntPtr inAQ, bool inImmediate);

[DllImport("/System/Library/Frameworks/AudioToolbox.framework/AudioToolbox")]
public static extern int AudioQueueDispose(IntPtr inAQ, bool inImmediate);

// Device enumeration
[DllImport("/System/Library/Frameworks/CoreAudio.framework/CoreAudio")]
public static extern int AudioObjectGetPropertyData(
    uint inObjectID,
    ref AudioObjectPropertyAddress inAddress,
    uint inQualifierDataSize,
    IntPtr inQualifierData,
    ref uint ioDataSize,
    IntPtr outData);
```

**Required Structures**:
```csharp
[StructLayout(LayoutKind.Sequential)]
public struct AudioStreamBasicDescription {
    public double mSampleRate;
    public uint mFormatID;
    public uint mFormatFlags;
    public uint mBytesPerPacket;
    public uint mFramesPerPacket;
    public uint mBytesPerFrame;
    public uint mChannelsPerFrame;
    public uint mBitsPerChannel;
    public uint mReserved;
}

[StructLayout(LayoutKind.Sequential)]
public struct AudioQueueBuffer {
    public uint mAudioDataBytesCapacity;
    public IntPtr mAudioData;
    public uint mAudioDataByteSize;
    public IntPtr mUserData;
    public uint mPacketDescriptionCapacity;
    public IntPtr mPacketDescriptions;
    public uint mPacketDescriptionCount;
}
```

##### 1.3 Update AudioEngine Initialization

**File to Modify**: `WaveTracker/Source/Audio/AudioEngine.cs`

**Change** (line 83):
```csharp
// FROM:
else if (OperatingSystem.IsMacOS()) {
    throw new NotImplementedException();
}

// TO:
else if (OperatingSystem.IsMacOS()) {
    audioCtx = new AudioContextMacOS();
}
```

##### 1.4 Update AudioDevice Class

**File to Modify**: `WaveTracker/Source/Audio/AudioDevice.cs`

**Change** (line 32):
```csharp
// FROM:
[SupportedOSPlatform("Macos")]
internal static AudioDevice DefaultMacosOutputDevice => throw new NotImplementedException();

// TO:
[SupportedOSPlatform("Macos")]
internal static AudioDevice DefaultMacosOutputDevice => new AudioDevice {
    Name = "Default Audio Device",
    DeviceID = 0, // kAudioObjectSystemObject
};
```

**Add Field** (after line 40):
```csharp
[SupportedOSPlatform("Macos")]
internal uint DeviceID;  // CoreAudio device ID
```

##### 1.5 Implementation Reference

**Similar Projects for Reference**:
- NAudio's CoreAudioApi implementation
- PortAudio C library (cross-platform audio I/O)
- OpenTK audio implementation for macOS
- .NET MAUI audio implementation

**Expected Effort**: 2-4 days for experienced developer familiar with CoreAudio

---

### 2. MIDI INPUT - CoreMIDI Implementation (HIGH - P1)

#### Current State
**Location**: `WaveTracker.Midi/MidiInDevices.cs` (lines 46-114)

```csharp
if (OperatingSystem.IsWindows()) {
    // Windows implementation exists
}
else if (OperatingSystem.IsLinux()) {
    // Linux ALSA implementation exists
}
// ❌ NO macOS BRANCH - Returns empty device list
```

**Impact**: MIDI keyboards and controllers **do not work** on macOS. Users cannot:
- Use MIDI keyboard for note input
- Receive MIDI clock/transport messages
- Use MIDI CC messages for parameter control
- Import MIDI data from external devices

This significantly impacts the user experience but is not a critical blocker for basic tracker functionality.

#### Why This Exists
- Windows uses `winmm.dll` MIDI APIs
- Linux uses ALSA sequencer APIs
- macOS requires CoreMIDI framework, which is **completely missing**

#### Implementation Required

##### 2.1 Create macOS MIDI Input Class

**File to Create**: `WaveTracker.Midi/MidiInMacOS.cs`

**Requirements**:
- Implement `IMidiIn` interface (defined in `WaveTracker.Midi/IMidiIn.cs`)
- Use CoreMIDI framework via P/Invoke
- Support the following interface methods/events:
  - `event EventHandler<MidiInMessageEventArgs> MessageReceived` - MIDI message callback
  - `event EventHandler<MidiInMessageEventArgs> ErrorReceived` - Error callback
  - `event EventHandler<MidiInSysexMessageEventArgs> SysexMessageReceived` - SysEx callback
  - `void Start()` - Begin receiving MIDI messages
  - `void Stop()` - Stop receiving MIDI messages
  - `void Dispose()` - Clean up resources

**Add OSPlatform Attribute**:
```csharp
[SupportedOSPlatform("MacOS")]
public class MidiInMacOS : IMidiIn, IDisposable
```

##### 2.2 Create CoreMIDI Interop Layer

**File to Create**: `WaveTracker.Midi/Interop/MacOS/CoreMidi.cs`

**Requirements**:
- P/Invoke declarations for CoreMIDI C APIs
- Framework: `CoreMIDI.framework`
- Library path: `/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI`

**Minimum Required APIs**:
```csharp
[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern int MIDIClientCreate(
    IntPtr name,
    MIDINotifyProc notifyProc,
    IntPtr notifyRefCon,
    out IntPtr outClient);

[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern int MIDIInputPortCreate(
    IntPtr client,
    IntPtr portName,
    MIDIReadProc readProc,
    IntPtr refCon,
    out IntPtr outPort);

[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern int MIDIPortConnectSource(
    IntPtr port,
    IntPtr source,
    IntPtr connRefCon);

[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern int MIDIGetNumberOfSources();

[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern IntPtr MIDIGetSource(int sourceIndex);

[DllImport("/System/Library/Frameworks/CoreMIDI.framework/CoreMIDI")]
public static extern int MIDIObjectGetStringProperty(
    IntPtr obj,
    IntPtr propertyID,
    out IntPtr str);

// Callback delegates
public delegate void MIDIReadProc(
    IntPtr pktlist,
    IntPtr readProcRefCon,
    IntPtr srcConnRefCon);

public delegate void MIDINotifyProc(
    IntPtr message,
    IntPtr refCon);
```

**Required Structures**:
```csharp
[StructLayout(LayoutKind.Sequential)]
public struct MIDIPacketList {
    public uint numPackets;
    public MIDIPacket packet; // First packet (variable length follows)
}

[StructLayout(LayoutKind.Sequential)]
public struct MIDIPacket {
    public ulong timeStamp;
    public ushort length;
    // byte data[256]; // Variable length data follows
}
```

##### 2.3 Update MidiInDevices Class

**File to Modify**: `WaveTracker.Midi/MidiInDevices.cs`

**Add macOS Branch** (after line 93):
```csharp
else if (OperatingSystem.IsMacOS()) {
    int sourceCount = CoreMidi.MIDIGetNumberOfSources();
    for (int i = 0; i < sourceCount; i++) {
        IntPtr source = CoreMidi.MIDIGetSource(i);
        CoreMidi.MIDIObjectGetStringProperty(
            source,
            CoreMidi.kMIDIPropertyName,
            out IntPtr namePtr);
        
        string name = Marshal.PtrToStringAuto(namePtr);
        CFRelease(namePtr);
        
        devices.Add(new MidiInDeviceID() {
            Name = name,
            SourceEndpoint = source,
        });
    }
}
```

**Update GetDevice Method** (after line 108):
```csharp
else if (OperatingSystem.IsMacOS()) {
    return new MidiInMacOS(id.SourceEndpoint);
}
```

##### 2.4 Update MidiInDeviceID Class

**File to Modify**: `WaveTracker.Midi/MidiInDevices.cs`

**Add Field** (after line 32):
```csharp
/// <summary>
/// Source endpoint (macOS only)
/// </summary>
[SupportedOSPlatform("MacOS")]
public IntPtr SourceEndpoint { get; internal set; }
```

##### 2.5 Implementation Notes

- CoreMIDI uses a callback-based architecture (not polling like ALSA)
- Must handle MIDI running status and packet parsing
- SysEx messages may be split across multiple packets
- Need to convert CoreMIDI packets to WaveTracker's `MidiEvent` format
- Thread-safety required for callback handlers

**Expected Effort**: 3-5 days for experienced developer familiar with CoreMIDI

---

### 3. FFMPEG ARCHITECTURE SUPPORT (MEDIUM - P1)

#### Current State
**Location**: `WaveTracker/WaveTracker.csproj` (line 56)

```xml
<PackageReference Include="FFmpeg.Native" Version="4.4.0.2386" />
```

**Runtime Folders Available**:
- ✅ `osx-x64/native/` - Intel macOS (x64) FFmpeg binaries - **EXISTS**
- ❌ `osx-arm64/native/` - ARM64 macOS FFmpeg binaries - **MISSING**

**Location**: `WaveTracker/Source/App.cs` (lines 183-189)

```csharp
string arch = Environment.Is64BitProcess ? "x64" : "x86";
string os = OperatingSystem.IsWindows() ? "win7"
    : OperatingSystem.IsLinux() ? "linux"
    : OperatingSystem.IsMacOS() ? "osx"  // ❌ Always uses "osx" regardless of architecture
    : throw new PlatformNotSupportedException();
ffmpeg.RootPath = Path.Combine(assemblyDirectory, "runtimes", $"{os}-{arch}", "native");
```

#### Impact

**Current Behavior on ARM64 Mac**:
- Application attempts to load x64 FFmpeg libraries on ARM64 system
- macOS Rosetta 2 translation **may** make this work, but:
  - **Severely degraded performance** (30-50% slower)
  - **Increased memory usage** (translation overhead)
  - **Potential compatibility issues** with native ARM64 .NET runtime
  - **Not officially supported or tested configuration**

**Affects**:
- Audio file import (MP3, FLAC, OGG, WAV, etc.) - Used in `Helpers.ReadAudioFile()`
- Sample preview playback - Used in `AudioEngine.PreviewStream`
- Audio decoding performance during import operations

#### Why This Exists

The `FFmpeg.Native` NuGet package (version 4.4.0.2386) was released in 2021 and **predates widespread ARM64 macOS support**. The package includes:
- ✅ Windows x86/x64
- ✅ Linux x64
- ✅ macOS x64 (Intel)
- ❌ macOS ARM64 (M1/M2/M3)

#### Implementation Required

##### 3.1 Update FFmpeg.Native Package

**Option A: Use Newer Package Version** (RECOMMENDED)

**Action**: Check for newer `FFmpeg.Native` package versions that include ARM64 support

**File to Modify**: `WaveTracker/WaveTracker.csproj`

**Steps**:
1. Check NuGet for FFmpeg.Native updates: https://www.nuget.org/packages/FFmpeg.Native
2. Test newer versions for ARM64 runtime support
3. Update package reference if ARM64 binaries are included
4. Update version constraint:
```xml
<PackageReference Include="FFmpeg.Native" Version="[LATEST_VERSION]" />
```

**Verification**:
```bash
# After package update, check for ARM64 binaries
ls WaveTracker/bin/Debug/net8.0/runtimes/
# Should see: osx-arm64/ directory
```

**Option B: Manual ARM64 Binary Addition** (IF PACKAGE UPDATE NOT AVAILABLE)

**Steps**:
1. Download ARM64 FFmpeg binaries for macOS from:
   - Official FFmpeg builds: https://evermeet.cx/ffmpeg/ (ARM64 static builds)
   - Or build from source: https://github.com/FFmpeg/FFmpeg

2. Required libraries (.dylib files):
   - `libavcodec.58.dylib` (or latest version)
   - `libavdevice.58.dylib`
   - `libavfilter.7.dylib`
   - `libavformat.58.dylib`
   - `libavutil.56.dylib`
   - `libswresample.3.dylib`
   - `libswscale.5.dylib`

3. Create directory structure:
```
WaveTracker/runtimes/osx-arm64/native/
```

4. Copy ARM64 .dylib files to this directory

5. Update `.csproj` to include these files:
```xml
<ItemGroup>
  <Content Include="runtimes/osx-arm64/native/*.dylib">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    <Link>runtimes/osx-arm64/native/%(Filename)%(Extension)</Link>
  </Content>
</ItemGroup>
```

##### 3.2 Update FFmpeg Path Resolution Logic

**File to Modify**: `WaveTracker/Source/App.cs`

**Change** (lines 183-189):
```csharp
// FROM:
string arch = Environment.Is64BitProcess ? "x64" : "x86";
string os = OperatingSystem.IsWindows() ? "win7"
    : OperatingSystem.IsLinux() ? "linux"
    : OperatingSystem.IsMacOS() ? "osx"
    : throw new PlatformNotSupportedException();
ffmpeg.RootPath = Path.Combine(assemblyDirectory, "runtimes", $"{os}-{arch}", "native");

// TO:
string arch;
string os;

if (OperatingSystem.IsWindows()) {
    os = "win7";
    arch = Environment.Is64BitProcess ? "x64" : "x86";
}
else if (OperatingSystem.IsLinux()) {
    os = "linux";
    arch = "x64";
}
else if (OperatingSystem.IsMacOS()) {
    os = "osx";
    // Detect ARM64 vs x64 on macOS
    arch = RuntimeInformation.ProcessArchitecture == Architecture.Arm64 ? "arm64" : "x64";
}
else {
    throw new PlatformNotSupportedException();
}

ffmpeg.RootPath = Path.Combine(assemblyDirectory, "runtimes", $"{os}-{arch}", "native");
```

**Required Using Statement** (add at top of file):
```csharp
using System.Runtime.InteropServices;
```

##### 3.3 Fallback Logic (Optional but Recommended)

**Add after FFmpeg path resolution**:
```csharp
// Fallback to x64 binaries if ARM64 not available (Rosetta 2 compatibility)
if (!Directory.Exists(ffmpeg.RootPath) && OperatingSystem.IsMacOS() && arch == "arm64") {
    Debug.WriteLine("ARM64 FFmpeg binaries not found, falling back to x64 (Rosetta 2)");
    ffmpeg.RootPath = Path.Combine(assemblyDirectory, "runtimes", "osx-x64", "native");
}
```

##### 3.4 Verification Testing

**Test Cases**:
1. **ARM64 Native**: Test on M1/M2/M3 Mac with native ARM64 binaries
2. **Rosetta 2 Fallback**: Test ARM64 Mac falling back to x64 binaries
3. **Import Performance**: Compare sample import speed (ARM64 vs x64 under Rosetta)
4. **File Format Support**: Test all supported formats (MP3, FLAC, OGG, WAV, AAC)

**Expected Performance**:
- ARM64 native: ~1.5-2x faster than Rosetta 2
- Rosetta 2: Acceptable performance for most use cases, but not optimal

**Expected Effort**: 1-2 days (if updated package available), 3-5 days (if manual binary compilation required)

---

### 4. FILE OPERATIONS - Open URL Functionality (LOW - P2)

#### Current State
**Location**: `WaveTracker/Source/Helpers.cs` (lines 478-484)

```csharp
public static void OpenExternally(string filepath) {
    if (OperatingSystem.IsWindows())
        Process.Start("explorer", filepath);
    else if (OperatingSystem.IsLinux())
        Process.Start("xdg-open", filepath);
    else
        throw new PlatformNotSupportedException();  // ❌ Throws on macOS
}
```

#### Impact
**Affected Features**:
- Help → Open Manual (line 232 in App.cs)
- Help → Effect List (line 238 in App.cs)
- Any file/URL opening from the application

**User Experience**:
- Application **crashes** when user tries to access help documentation
- Cannot open external URLs from within the application
- Workaround: Users must manually type/navigate to documentation URLs

**Severity**: LOW - Does not affect core music creation functionality, but impacts user experience and discoverability of features.

#### Why This Exists
- Windows uses `explorer.exe` to open files/URLs with default application
- Linux uses `xdg-open` standard
- macOS equivalent is `open` command, which is **missing**

#### Implementation Required

##### 4.1 Add macOS Support

**File to Modify**: `WaveTracker/Source/Helpers.cs`

**Change** (lines 478-484):
```csharp
// FROM:
public static void OpenExternally(string filepath) {
    if (OperatingSystem.IsWindows())
        Process.Start("explorer", filepath);
    else if (OperatingSystem.IsLinux())
        Process.Start("xdg-open", filepath);
    else
        throw new PlatformNotSupportedException();
}

// TO:
public static void OpenExternally(string filepath) {
    if (OperatingSystem.IsWindows())
        Process.Start("explorer", filepath);
    else if (OperatingSystem.IsLinux())
        Process.Start("xdg-open", filepath);
    else if (OperatingSystem.IsMacOS())
        Process.Start("open", filepath);
    else
        throw new PlatformNotSupportedException();
}
```

##### 4.2 Error Handling Enhancement (Recommended)

**Replace the entire method** with more robust implementation:
```csharp
public static void OpenExternally(string filepath) {
    try {
        ProcessStartInfo psi = new ProcessStartInfo();
        psi.UseShellExecute = true;
        psi.FileName = filepath;
        
        if (OperatingSystem.IsWindows()) {
            // Windows: Use explorer for files, direct launch for URLs
            if (Uri.TryCreate(filepath, UriKind.Absolute, out Uri uri) && uri.Scheme != "file") {
                // It's a URL, can launch directly
                Process.Start(psi);
            } else {
                // It's a file path, use explorer
                psi.FileName = "explorer";
                psi.Arguments = filepath;
                Process.Start(psi);
            }
        }
        else if (OperatingSystem.IsLinux()) {
            psi.FileName = "xdg-open";
            psi.Arguments = filepath;
            Process.Start(psi);
        }
        else if (OperatingSystem.IsMacOS()) {
            psi.FileName = "open";
            psi.Arguments = filepath;
            Process.Start(psi);
        }
        else {
            throw new PlatformNotSupportedException();
        }
    }
    catch (Exception ex) {
        Debug.WriteLine($"Failed to open externally: {filepath}, Error: {ex.Message}");
        throw;
    }
}
```

##### 4.3 Testing

**Test Cases**:
1. Open URL: `https://wavetracker.org/documentation`
2. Open local file: `~/Documents/song.wtm`
3. Open help from menu: Help → Open Manual
4. Open effect list: Help → Effect List

**Expected Behavior**:
- URLs open in default web browser (Safari, Chrome, Firefox, etc.)
- Files open in default application for file type
- No crashes or exceptions

**Expected Effort**: 15-30 minutes (trivial change)

---

### 5. BUILD CONFIGURATION - Platform Targeting (MEDIUM - P1)

#### Current State
**Location**: `WaveTracker/WaveTracker.csproj` (line 9)

```xml
<Platforms>AnyCPU;x86;x64</Platforms>
```

**Location**: `WaveTracker.sln` (lines 11-31)

```
GlobalSection(SolutionConfigurationPlatforms) = preSolution
    Debug|Any CPU = Debug|Any CPU
    Debug|x64 = Debug|x64
    Debug|x86 = Debug|x86
    Release|Any CPU = Release|Any CPU
    Release|x64 = Release|x64
    Release|x86 = Release|x86
EndGlobalSection
```

#### Impact

**Current Behavior**:
- No explicit ARM64 build configuration
- "AnyCPU" platform **should** work on ARM64, but:
  - Not explicitly tested or validated
  - May cause issues with native dependencies
  - Unclear optimization for ARM64 architecture

**Affects**:
- Build targeting and optimization
- Runtime performance (JIT compilation optimization)
- Native interop compatibility
- Deployment package clarity

**Issues**:
1. **No ARM64-specific builds** for distribution
2. **AnyCPU builds may not be optimal** for ARM64 performance
3. **Native dependencies** (FFmpeg, CoreAudio) may not be properly resolved
4. **Publish profiles** don't target ARM64 explicitly

#### Implementation Required

##### 5.1 Update Project Platform Targets

**File to Modify**: `WaveTracker/WaveTracker.csproj`

**Change** (line 9):
```xml
<!-- FROM: -->
<Platforms>AnyCPU;x86;x64</Platforms>

<!-- TO: -->
<Platforms>AnyCPU;x86;x64;ARM64</Platforms>
```

##### 5.2 Add Runtime Identifiers

**Add to** `WaveTracker/WaveTracker.csproj` (after PropertyGroup):
```xml
<PropertyGroup>
  <!-- Existing properties... -->
  
  <!-- Runtime Identifiers for publishing -->
  <RuntimeIdentifiers>win-x86;win-x64;linux-x64;osx-x64;osx-arm64</RuntimeIdentifiers>
</PropertyGroup>
```

##### 5.3 Update Solution Configuration

**File to Modify**: `WaveTracker.sln`

**Add ARM64 configurations** (in GlobalSection(SolutionConfigurationPlatforms)):
```
Debug|Any CPU = Debug|Any CPU
Debug|x64 = Debug|x64
Debug|x86 = Debug|x86
Debug|ARM64 = Debug|ARM64
Release|Any CPU = Release|Any CPU
Release|x64 = Release|x64
Release|x86 = Release|x86
Release|ARM64 = Release|ARM64
```

**Add ARM64 project configurations** (in GlobalSection(ProjectConfigurationPlatforms)):
```
{464F6F30-ABF5-419A-B666-311360D7C723}.Debug|ARM64.ActiveCfg = Debug|ARM64
{464F6F30-ABF5-419A-B666-311360D7C723}.Debug|ARM64.Build.0 = Debug|ARM64
{464F6F30-ABF5-419A-B666-311360D7C723}.Release|ARM64.ActiveCfg = Release|ARM64
{464F6F30-ABF5-419A-B666-311360D7C723}.Release|ARM64.Build.0 = Release|ARM64
```

##### 5.4 Create ARM64 Publish Profile (Optional)

**Create File**: `WaveTracker/Properties/PublishProfiles/macOS-ARM64.pubxml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <PublishProtocol>FileSystem</PublishProtocol>
    <Configuration>Release</Configuration>
    <Platform>ARM64</Platform>
    <TargetFramework>net8.0</TargetFramework>
    <RuntimeIdentifier>osx-arm64</RuntimeIdentifier>
    <SelfContained>true</SelfContained>
    <PublishSingleFile>false</PublishSingleFile>
    <PublishReadyToRun>true</PublishReadyToRun>
    <PublishDir>bin\Release\net8.0\osx-arm64\publish\</PublishDir>
  </PropertyGroup>
</Project>
```

##### 5.5 Build Commands

**For Development (AnyCPU - runs on all platforms)**:
```bash
dotnet build -c Debug
```

**For ARM64-Specific Testing**:
```bash
dotnet build -c Debug --arch arm64
```

**For Release Distribution (ARM64 macOS)**:
```bash
dotnet publish -c Release -r osx-arm64 --self-contained true
```

**For Universal macOS Build (Both x64 and ARM64)**:
```bash
# Build both architectures
dotnet publish -c Release -r osx-x64 --self-contained true
dotnet publish -c Release -r osx-arm64 --self-contained true

# Combine into Universal Binary using lipo (on macOS only)
lipo -create \
  bin/Release/net8.0/osx-x64/publish/WaveTracker \
  bin/Release/net8.0/osx-arm64/publish/WaveTracker \
  -output WaveTracker-Universal
```

##### 5.6 Verification

**Test Builds**:
1. ✅ `dotnet build` succeeds with ARM64 platform
2. ✅ Published ARM64 output includes all dependencies
3. ✅ Native libraries (FFmpeg) are correct architecture
4. ✅ Application launches on M1/M2/M3 Mac without Rosetta

**Check Architecture**:
```bash
# On macOS, verify binary architecture
file WaveTracker
# Should show: Mach-O 64-bit executable arm64

# Or use:
lipo -info WaveTracker
```

**Expected Effort**: 1 day (configuration and testing)

---

## Additional Considerations

### 6. MonoGame Framework Compatibility

**Status**: ✅ **COMPATIBLE**

**Package**: `MonoGame.Framework.DesktopGL` Version 3.8.2.1105

**Analysis**:
- MonoGame.Framework.DesktopGL uses OpenGL for rendering
- OpenGL is fully supported on macOS (via deprecated but functional OpenGL 4.1)
- .NET wrapper works correctly on ARM64 macOS
- No changes required

**Note**: macOS deprecated OpenGL in favor of Metal, but OpenGL 4.1 still works in macOS Tahoe. Future-proofing may require:
- Migration to MonoGame Metal backend (when available)
- Or using MoltenVK (Vulkan-to-Metal translation layer)

**Current Status**: Works without modification

---

### 7. System.Windows.Extensions Dependency

**Status**: ⚠️ **CONDITIONAL**

**Location**: `WaveTracker/WaveTracker.csproj` (line 64)
```xml
<PackageReference Include="System.Windows.Extensions" Version="8.0.0" Condition=" '$(OS)' == 'Windows_NT' " />
```

**Analysis**:
- Package is **Windows-only** (correct condition)
- Only included when building on Windows
- No macOS impact or changes required

**Current Status**: Correctly configured

---

### 8. NativeFileDialogs.NET Compatibility

**Status**: ✅ **COMPATIBLE**

**Package**: `NativeFileDialogs.NET` Version 1.2.1

**Analysis**:
- Cross-platform native file dialog library
- **Already includes macOS support** (verified in runtime binaries)
- Uses Cocoa framework for macOS dialogs
- Library detected in build output: `libnfd.dylib` (line 9 of FFmpeg native listing)

**File Location**: `runtimes/osx-x64/native/libnfd.dylib`

**ARM64 Status**:
- ⚠️ Currently only x64 version present
- May need ARM64 version or will run under Rosetta 2
- Check newer package version for ARM64 support

**Recommendation**: Update to latest version if available
```xml
<PackageReference Include="NativeFileDialogs.NET" Version="[LATEST]" />
```

**Current Status**: Works but may need ARM64 update

---

### 9. Other NuGet Packages

**Status**: ✅ **COMPATIBLE**

All other packages are platform-independent or have full .NET 8.0 support:

| Package | Version | macOS ARM64 Support |
|---------|---------|---------------------|
| FontStashSharp.MonoGame | 1.3.9 | ✅ Full support |
| NCalcSync | 5.2.10 | ✅ Full support |
| protobuf-net | 3.2.30 | ✅ Full support |
| TextCopy | 6.2.1 | ✅ Full support |
| FFmpeg.AutoGen | 4.4.0 | ✅ Full support (wrapper only) |

**No changes required for these packages.**

---

## Implementation Roadmap

### Phase 1: Critical Audio Support (P0) - WEEKS 1-2
**Blockers**: Application cannot run without this

1. ✅ **Week 1**: CoreAudio Implementation
   - [ ] Day 1-2: Research CoreAudio API and design architecture
   - [ ] Day 3-5: Implement AudioContextMacOS class
   - [ ] Day 5-7: Implement CoreAudio interop layer
   
2. ✅ **Week 2**: Audio Integration and Testing
   - [ ] Day 1-2: Integrate with AudioEngine
   - [ ] Day 3-4: Test audio output (sample rate, latency, buffering)
   - [ ] Day 5: Fix bugs and optimize performance

**Deliverable**: Application launches and plays audio on macOS ARM64

---

### Phase 2: MIDI and FFmpeg (P1) - WEEKS 3-5

3. ✅ **Week 3**: MIDI Support
   - [ ] Day 1-2: Research CoreMIDI API
   - [ ] Day 3-5: Implement MidiInMacOS class
   - [ ] Day 5-7: Implement CoreMIDI interop layer
   
4. ✅ **Week 4**: MIDI Integration
   - [ ] Day 1-2: Integrate with MidiInDevices
   - [ ] Day 3-4: Test MIDI input (keyboards, controllers)
   - [ ] Day 5: Handle edge cases and fix bugs

5. ✅ **Week 5**: FFmpeg ARM64
   - [ ] Day 1-2: Source/build ARM64 FFmpeg binaries
   - [ ] Day 3: Update project configuration
   - [ ] Day 4-5: Test audio import functionality
   - [ ] Performance benchmarking (ARM64 vs Rosetta)

**Deliverable**: MIDI keyboards work, audio import is native ARM64

---

### Phase 3: Polish and Build (P2) - WEEK 6

6. ✅ **Week 6**: Final Integration
   - [ ] Day 1: Fix "Open URL" functionality
   - [ ] Day 2: Update build configuration for ARM64
   - [ ] Day 3-4: End-to-end testing on M1/M2/M3 hardware
   - [ ] Day 5: Create release builds and documentation

**Deliverable**: Fully functional ARM64 macOS release build

---

### Phase 4: Release and Documentation - WEEK 7

7. ✅ **Week 7**: Release Preparation
   - [ ] Day 1-2: Create installation documentation for macOS
   - [ ] Day 3: Build and sign macOS .app bundle
   - [ ] Day 4: Test distribution package
   - [ ] Day 5: Update README.md and release notes

**Deliverable**: macOS ARM64 build ready for public release

---

## Testing Requirements

### Test Devices Required
- ✅ **M1/M2/M3 MacBook/iMac** running macOS Tahoe (or latest)
- ✅ Optional: Intel Mac for x64 compatibility testing

### Test Scenarios

#### Critical Path Testing
1. **Launch Test**
   - [ ] Application launches without crashes
   - [ ] No NotImplementedException errors
   - [ ] UI renders correctly

2. **Audio Output Test**
   - [ ] Audio plays through default device
   - [ ] Audio plays through selected device
   - [ ] Multiple sample rates work (44.1k, 48k, 96k)
   - [ ] Latency settings work correctly
   - [ ] No audio glitches or dropouts

3. **MIDI Input Test**
   - [ ] MIDI devices are detected and listed
   - [ ] MIDI note input works correctly
   - [ ] MIDI velocity is captured
   - [ ] MIDI CC messages work
   - [ ] Multiple MIDI devices can be switched

4. **Audio Import Test**
   - [ ] Import MP3 file
   - [ ] Import FLAC file
   - [ ] Import OGG file
   - [ ] Import WAV file
   - [ ] Performance is acceptable (not slow)

5. **File Operations Test**
   - [ ] Help → Open Manual works
   - [ ] Help → Effect List works
   - [ ] External URLs open in browser

#### Performance Testing
- [ ] CPU usage during playback (should be <10% on M1)
- [ ] Audio latency measurement (should match configured value)
- [ ] Sample import speed (compare to Intel Mac)
- [ ] Memory usage (should be similar to other platforms)

#### Compatibility Testing
- [ ] Test on M1 chip (first generation)
- [ ] Test on M2 chip
- [ ] Test on M3 chip (if available)
- [ ] Test on different macOS versions (Monterey, Ventura, Sonoma, Tahoe)

---

## Dependency Matrix

| Task | Depends On | Blocks |
|------|------------|--------|
| CoreAudio Implementation | None | All other tasks |
| AudioEngine Integration | CoreAudio Implementation | Launch, Playback |
| CoreMIDI Implementation | CoreAudio Implementation | MIDI Input |
| FFmpeg ARM64 | None | Audio Import Performance |
| Open URL Fix | None | Help Access |
| Build Configuration | None | Distribution |

**Critical Path**: CoreAudio → AudioEngine Integration → Testing → Release

---

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| CoreAudio complexity | **MEDIUM** | **CRITICAL** | Allocate extra time, research existing implementations |
| FFmpeg ARM64 unavailable | **LOW** | **MEDIUM** | Fall back to Rosetta 2, acceptable performance |
| MonoGame compatibility issues | **LOW** | **HIGH** | Test early on real hardware, OpenGL deprecation is known but still works |
| MIDI device compatibility | **MEDIUM** | **MEDIUM** | Test with multiple MIDI devices, handle edge cases |
| Performance issues | **LOW** | **MEDIUM** | Profile early, optimize hot paths |

---

## Effort Estimation

### Developer Time (Experienced C#/.NET developer)

| Task | Best Case | Likely Case | Worst Case |
|------|-----------|-------------|------------|
| CoreAudio Implementation | 2 days | 4 days | 7 days |
| CoreMIDI Implementation | 3 days | 5 days | 10 days |
| FFmpeg ARM64 | 1 day | 2 days | 5 days |
| Build Configuration | 0.5 days | 1 day | 2 days |
| Testing | 2 days | 4 days | 7 days |
| Documentation | 1 day | 2 days | 3 days |
| **TOTAL** | **9.5 days** | **18 days** | **34 days** |

**Recommended Timeline**: 4-6 weeks with 1 experienced developer

---

## Code Examples Summary

### Example 1: AudioContextMacOS Structure

```csharp
[SupportedOSPlatform("MacOS")]
internal class AudioContextMacOS : IAudioContext {
    private IntPtr audioQueue;
    private AudioQueueBuffer[] buffers;
    private bool isOpen;
    
    public bool Open(AudioDevice device) {
        // Initialize CoreAudio queue
        // Allocate buffers
        // Set callbacks
    }
    
    public void Write(float[] buffer) {
        // Convert to native format
        // Enqueue buffer to CoreAudio
    }
    
    public List<AudioDevice> EnumerateAudioDevices() {
        // Query CoreAudio for available devices
    }
    
    // ... other interface methods
}
```

### Example 2: MidiInMacOS Structure

```csharp
[SupportedOSPlatform("MacOS")]
public class MidiInMacOS : IMidiIn {
    private IntPtr midiClient;
    private IntPtr inputPort;
    
    public event EventHandler<MidiInMessageEventArgs> MessageReceived;
    
    public MidiInMacOS(IntPtr sourceEndpoint) {
        // Create MIDI client
        // Create input port
        // Connect to source
    }
    
    private void OnMidiPacketsReceived(IntPtr pktlist, IntPtr readProcRefCon, IntPtr srcConnRefCon) {
        // Parse MIDI packets
        // Convert to MidiEvent
        // Trigger MessageReceived event
    }
    
    // ... other interface methods
}
```

---

## Verification Checklist

Upon completion, verify the following:

### Functional Requirements
- [ ] Application launches on macOS ARM64 without errors
- [ ] Audio output works through default device
- [ ] Audio output works through selected device
- [ ] All sample rates are functional (11025, 22050, 44100, 48000, 96000 Hz)
- [ ] MIDI devices are detected
- [ ] MIDI input works correctly
- [ ] Audio file import works (MP3, FLAC, OGG, WAV)
- [ ] Help → Open Manual works
- [ ] Help → Effect List works
- [ ] All existing features work as on Windows/Linux

### Performance Requirements
- [ ] CPU usage is reasonable (<15% during playback)
- [ ] Audio latency matches configured setting
- [ ] Audio import is reasonably fast (native ARM64 performance)
- [ ] No audio dropouts or glitches
- [ ] UI is responsive

### Build Requirements
- [ ] ARM64 build configuration exists
- [ ] ARM64 publish profile exists
- [ ] Release build includes all dependencies
- [ ] ARM64 FFmpeg binaries are included
- [ ] Application binary is ARM64 architecture

### Documentation Requirements
- [ ] README updated with macOS support
- [ ] Build instructions for macOS included
- [ ] Known issues documented
- [ ] macOS-specific requirements listed

---

## Conclusion

**Total Incompatibilities**: 5 major issues

**Critical Blockers**: 1 (Audio Output)

**High Priority**: 2 (MIDI Input, FFmpeg ARM64)

**Medium Priority**: 1 (Build Configuration)

**Low Priority**: 1 (Open URL)

**Estimated Implementation Time**: 4-6 weeks (1 experienced developer)

**Feasibility**: **HIGH** - All required APIs exist on macOS, implementations follow established patterns from Windows/Linux versions

**Recommendation**: **PROCEED WITH IMPLEMENTATION** - The effort is justified by the growing ARM64 macOS user base and modern hardware adoption.

---

## References and Resources

### Apple Documentation
- CoreAudio Programming Guide: https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/CoreAudioOverview/
- Audio Queue Services Reference: https://developer.apple.com/documentation/audiotoolbox/audio_queue_services
- CoreMIDI Programming Guide: https://developer.apple.com/documentation/coremidi

### FFmpeg Resources
- FFmpeg macOS ARM64 builds: https://evermeet.cx/ffmpeg/
- FFmpeg source: https://github.com/FFmpeg/FFmpeg

### Similar Projects
- NAudio (Windows audio library with some macOS support)
- PortAudio (cross-platform audio I/O library)
- RtMidi (cross-platform MIDI library)

### .NET Resources
- .NET 8 macOS ARM64 support: https://docs.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8
- Runtime Identifiers: https://docs.microsoft.com/en-us/dotnet/core/rid-catalog

---

**Report End**

*This report provides a complete, actionable roadmap for implementing full macOS Tahoe (ARM64, 64-bit) support for WaveTracker. Each incompatibility is documented with specific code locations, required changes, implementation details, and effort estimates.*
