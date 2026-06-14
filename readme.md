<div align="center">
  <h2>Advanced Music Player Module for Roblox</h1>
</div>
A feature-rich, production-ready music player module for Roblox with crossfading, playlist management, and comprehensive playback controls.

&nbsp;
<div align="center">

  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge&logo=opensourceinitiative&logoColor=white" />
  </a>
  <a href="https://create.roblox.com/">
    <img src="https://img.shields.io/badge/Roblox-Engine-FF3B3B?style=for-the-badge&logo=roblox&logoColor=white" />
  </a>
  <a href="https://luau.org/">
    <img src="https://img.shields.io/badge/Luau-5.2-0EA5E9?style=for-the-badge&logo=robloxstudio&logoColor=white" />
  </a>
  <a href="https://github.com/breadddevv/roblox-musicloader/releases">
    <img src="https://img.shields.io/github/v/release/breadddevv/roblox-musicloader?style=for-the-badge&color=22C55E" />
  </a>
  <a href="https://github.com/breadddevv/roblox-musicloader/issues">
    <img src="https://img.shields.io/github/issues/breadddevv/roblox-musicloader?style=for-the-badge&color=F59E0B" />
  </a>
  <a href="https://github.com/breadddevv/roblox-musicloader/stargazers">
    <img src="https://img.shields.io/github/stars/breadddevv/roblox-musicloader?style=for-the-badge&color=8B5CF6" />
  </a>

</div>
&nbsp;

> [!IMPORTANT]
> This software is not provided with the method "Plug N' Play", requiring some setup before enjoying it.

<a href="https://create.roblox.com/store/asset/134623701698976">
  <img src="./assets/button.png" width=225 alt="Music Player Module" />
</a>

## ✨ Features

- 🎵 **Crossfade** - Smooth transitions between songs (adjustable)
- ⏯️ **Playback Control** - Play, Pause, Resume, Stop
- ⏭️ **Navigation** - Next/Previous with shuffle awareness
- 🔀 **Shuffle** - Randomize playlist order
- 🔁 **Repeat Modes** - None, All, or Single song repeat
- 🎚️ **Volume Control** - Smooth volume transitions with mute toggle
- 🎵 **PlayByName** - Play specific songs from playlist
- ➕/➖ **Dynamic Playlist** - Add/remove songs at runtime
- ⏩ **Seek** - Jump to any position in current song
- 📊 **Progress Tracking** - Get current position and percentages
- 📃 **Playlist Management** - Full playlist inspection
- 🧹 **Memory Safe** - Automatic connection cleanup
- ⚠️ **Error Handling** - Robust error handling with safe fallbacks

## 📋 Prerequisites

- Roblox Studio
- Basic understanding of ModuleScripts
- Sound objects in your game

## 🚀 Installation

1. **Download the Module**
   - Copy the `MusicController` module script
   - Create a new ModuleScript in `ReplicatedStorage` or `ServerScriptService`
   - Paste the code

2. **Set Up Sounds**
   ```lua
   -- Create a folder for your sounds
   local SoundFolder = Instance.new("Folder")
   SoundFolder.Name = "Sounds"
   SoundFolder.Parent = script -- Parent to your module script
   
   -- Add your Sound objects
   local MySound = Instance.new("Sound")
   MySound.Name = "My Awesome Song"
   MySound.SoundId = "rbxassetid://1234567890"
   MySound.Parent = SoundFolder
   ```

3. **Require the Module**
   ```lua
   local MusicPlayer = require(path.to.MusicPlayer)
   ```

## 🎮 Usage Examples

### Basic Setup
```lua
local MusicPlayer = require(script.Parent.MusicPlayer)

-- Initialize and start playing
MusicPlayer:Start()
```

### Complete Control Example
```lua
local MusicPlayer = require(script.Parent.MusicPlayer)

-- Load music (automatically called in Start)
MusicPlayer:LoadMusic()

-- Configure player
MusicPlayer:SetVolume(0.5)
MusicPlayer:SetRepeatMode("all")
MusicPlayer:SetCrossfadeTime(3)
MusicPlayer:Shuffle()

-- Play specific song
MusicPlayer:PlayByName("Battle Theme")

-- Control playback
task.wait(10)
MusicPlayer:Pause()
task.wait(2)
MusicPlayer:Resume()

-- Skip to next
MusicPlayer:Next()

-- Check progress
local progress = MusicPlayer:GetProgress()
print(string.format("Progress: %.1f%%", progress.percentage * 100))

-- Clean up when done
MusicPlayer:Destroy()
```

### Dynamic Playlist Management
```lua
local MusicPlayer = require(script.Parent.MusicPlayer)

local newSong = Instance.new("Sound")
newSong.Name = "New Track"
newSong.SoundId = "rbxassetid://0987654321"
MusicPlayer:AddSound(newSong)

-- Remove song by name
MusicPlayer:RemoveSound("Old Track")

-- Remove by index
MusicPlayer:RemoveSound(3)
```

### UI Integration Example (cool features)
```lua
-- Button connections
playButton.MouseButton1Click:Connect(function()
    if MusicPlayer:GetCurrent().state == 2 then -- Paused
        MusicPlayer:Resume()
    else
        MusicPlayer:Play()
    end
end)

nextButton.MouseButton1Click:Connect(function()
    MusicPlayer:Next()
end)

prevButton.MouseButton1Click:Connect(function()
    MusicPlayer:Previous()
end)

shuffleButton.MouseButton1Click:Connect(function()
    MusicPlayer:Shuffle()
end)

repeatButton.MouseButton1Click:Connect(function()
    local modes = {"none", "all", "one"}
    local current = MusicPlayer:GetCurrent().repeatMode
    local nextMode = modes[(current % 3) + 1]
    MusicPlayer:SetRepeatMode(nextMode)
end)

-- Progress bar
game:GetService("RunService").Heartbeat:Connect(function()
    local progress = MusicPlayer:GetProgress()
    progressBar.Size = UDim2.new(progress.percentage, 0, 1, 0)
    timeLabel.Text = string.format("%02d:%02d / %02d:%02d",
        math.floor(progress.current / 60),
        math.floor(progress.current % 60),
        math.floor(progress.total / 60),
        math.floor(progress.total % 60)
    )
end)
```

## 📚 API Reference

### Playback Control
| Method | Description | Returns |
|--------|-------------|---------|
| `:Start()` | Loads music and begins playing | `self` |
| `:Play()` | Plays current/selected song | `boolean` |
| `:Pause()` | Pauses current song | `boolean` |
| `:Resume()` | Resumes paused song | `boolean` |
| `:Stop()` | Stops playback and cleans up | `boolean` |
| `:Next()` | Plays next song | `boolean` |
| `:Previous()` | Plays previous song | `boolean` |
| `:Seek(time)` | Jumps to position in seconds | `boolean` |

### Volume Control
| Method | Description | Returns |
|--------|-------------|---------|
| `:SetVolume(volume)` | Sets volume (0-1) with smooth transition | `boolean` |
| `:Mute()` | Toggles mute | `void` |
| `:VolumeUp()` | Sets volume to 0.07 | `void` |
| `:VolumeDown()` | Sets volume to 0.01 | `void` |

### Playlist Management
| Method | Description | Returns |
|--------|-------------|---------|
| `:LoadMusic()` | Loads sounds from `Sounds` folder | `number` |
| `:AddSound(sound)` | Adds sound to playlist | `boolean` |
| `:RemoveSound(index/name)` | Removes sound by index or name | `boolean` |
| `:PlayByName(name)` | Plays song by name | `boolean` |
| `:Shuffle()` | Randomizes playlist order | `boolean` |
| `:SetRepeatMode(mode)` | Sets repeat mode ("none"/"all"/"one") | `boolean` |
| `:SetCrossfadeTime(seconds)` | Sets crossfade duration | `boolean` |

### Information Methods
| Method | Description | Returns |
|--------|-------------|---------|
| `:GetProgress()` | Gets current playback progress | `table` |
| `:GetPlaylist()` | Gets full playlist info | `table` |
| `:GetCurrent()` | Gets current song info | `table` |
| `:Destroy()` | Cleans up all resources | `void` |

### Return Value Formats

**GetProgress()**
```lua
{
    current = 45.5,  -- Current position in seconds
    total = 180.0,   -- Total length in seconds
    percentage = 0.2528  -- Progress as decimal (0-1)
}
```

**GetCurrent()**
```lua
{
    sound = SoundObject,
    index = 2,
    name = "Song Name",
    duration = 180.0,
    position = 45.5,
    state = 1,  -- 0=Stopped, 1=Playing, 2=Paused, 3=Loading
    volume = 0.5,
    repeatMode = 1,  -- 0=None, 1=All, 2=One
    shuffled = true
}
```

**GetPlaylist()**
```lua
{
    {index = 1, name = "Song 1", duration = 180.0, isCurrent = false},
    {index = 2, name = "Song 2", duration = 210.0, isCurrent = true},
    {index = 3, name = "Song 3", duration = 165.0, isCurrent = false}
}
```

## ⚠️ DISCLAIMER

**AS-IS USE NOTICE**

This software is provided "AS IS", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. 

**By using this module, you acknowledge that:**

1. The software may contain bugs, errors, or vulnerabilities
2. You assume all risks associated with its use
3. The author(s) shall not be held liable for any claims, damages, or other liabilities arising from its use
4. You are responsible for testing and validating the software in your environment

**Any modifications, misuse, or improper implementation of this software are solely the responsibility of the end user. If something breaks because you tweaked the code, that's on you.**

## 🐛 Reporting Bugs

Found a bug? Let us know! Please follow the template below when creating an issue.

### Issue Template

```markdown
**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots/Videos**
If applicable, add screenshots or screen recordings to help explain your problem.

**Environment (please complete the following information):**
- Roblox Studio Version: [e.g., 0.600.0.6000407]
- Module Version: [e.g., 1.0.0]
- Operating System: [e.g., Windows 11]
- Reproduction Place: [Link to place file if possible]

**Additional context**
Add any other context about the problem here.

**Code Sample**
```lua
-- Provide code that demonstrates the issue
local MusicPlayer = require(path.to.module)
-- ... your code here ...
```

**Checklist before submitting:**
- [ ] I have searched for existing issues
- [ ] I have tested with the latest version
- [ ] I can reproduce the issue consistently
- [ ] I have not modified the module source code

### Bug Report Guidelines

1. **Check Existing Issues** - Search before creating a new issue
2. **Use the Template** - Fill out all sections of the template
3. **Be Specific** - Provide exact error messages and reproduction steps
4. **Include Code** - Share minimal code that demonstrates the issue
5. **Stay Updated** - Test with the latest version before reporting

### Where to Report

Create issues on the [GitHub Issues page](https://github.com/breadddevv/roblox-musicloader/issues)

**Response Time:** Expect a response within 2-3 business days

## 🛠️ Troubleshooting

### Common Issues

**Q: No music plays after calling Start()**
- Ensure your Sounds folder contains Sound objects
- Check that SoundIds are valid
- Verify sounds are not set to Volume 0

**Q: Crossfade isn't working smoothly**
- Adjust crossfade time: `MusicPlayer:SetCrossfadeTime(2)`
- Ensure you have at least 2 songs in playlist
- Check that sounds are long enough for crossfade

**Q: Memory issues with long playlists**
- Call `:Destroy()` when player is no longer needed
- Remove unused sounds with `:RemoveSound()`

**Q: Shuffle doesn't seem random**
- Call `:Shuffle()` again to reseed
- Check that `:SetRepeatMode("all")` is set for continuous shuffle

## 📦 Dependencies

- None! Pure Roblox Lua

## 🔧 Compatibility

- Roblox Studio 2020+
- All Roblox platforms (PC, Mobile, Console, VR)
- No external API calls required

## 📝 Changelog

### Version 1.0.0
- Initial release
- Full playback controls
- Crossfade implementation
- Dynamic playlist management
- Progress tracking
- Memory-safe cleanup

## 🤝 Contributing

While this project is provided as-is, contributions are welcome! 

To contribute:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

**Note:** By contributing, you agree that your code will be licensed under the same MIT license.

## 📄 License

MIT License - See LICENSE file for details

## 🙏 Acknowledgments

- Coded by [@TiiLxm](https://www.roblox.com/users/4831046746/profile) (person who owns this repository, [@breadddevv](https://github.com/breadddevv))
- Enhanced with community feedback
- Special thanks to Roblox developers for the Sound and Tween APIs

## 📞 Contact

- **Issues:** GitHub Issues (preferred)
- **Discussions:** GitHub Discussions
- **Emergency:** Create an issue with [URGENT] tag

---

**Made with 🎵 for the Roblox community**

*Remember: This software is provided AS-IS. You break it, you bought it.*