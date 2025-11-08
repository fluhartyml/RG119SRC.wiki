# Getting Started with RG119SRC

This guide will walk you through obtaining, building, and running your own Renegade BBS v1.19 system on modern Windows platforms.

## Prerequisites

### System Requirements

**Minimum Requirements:**
- **Operating System**: Windows XP or later (32-bit or 64-bit)
- **Processor**: Pentium-class or equivalent
- **Memory**: 64 MB RAM
- **Storage**: 50 MB available disk space
- **Network**: Optional - for telnet/internet connectivity

**Recommended Requirements:**
- **Operating System**: Windows 7 or later
- **Processor**: Modern multi-core processor
- **Memory**: 256 MB RAM or more
- **Storage**: 200 MB for system and user data
- **Network**: Broadband connection for telnet BBS operation

### Development Tools (For Building from Source)

To compile RG119SRC from source, you'll need one of the following Pascal compilers:

- **Borland Pascal 7.0** (BP) - The classic DOS-era compiler
- **Virtual Pascal** (VP) - Free 32-bit Pascal compiler with Win32 support
- **Free Pascal** (FPC) - Modern, open-source Pascal compiler (with compatibility mode)

## Installation

### Option 1: Pre-compiled Binaries

1. **Download the Latest Release**
   ```
   Visit: https://github.com/fluhartyml/RG119SRC/releases
   Download the latest binary package
   ```

2. **Extract Files**
   ```
   Extract the archive to your desired installation directory
   Example: C:\RG119
   ```

3. **Verify Installation**
   ```
   Check that the following files are present:
   - RG.EXE (Main BBS executable)
   - Configuration files
   - Data directories
   ```

### Option 2: Building from Source

1. **Clone the Repository**
   ```bash
   git clone https://github.com/fluhartyml/RG119SRC.git
   cd RG119SRC
   ```

2. **Choose Your Build Method**

   **For Borland Pascal:**
   ```cmd
   BUILDBP.CMD
   ```

   **For Virtual Pascal:**
   ```cmd
   BUILDVP.CMD
   ```

3. **Copy Executables**

   **For Borland Pascal:**
   ```cmd
   COPYEXEBP.CMD
   ```

   **For Virtual Pascal:**
   ```cmd
   COPYEXEVP.CMD
   ```

4. **Verify Build**
   ```
   Check the output directory for compiled executables
   Review COMPILE.TXT for additional build information
   ```

## Initial Configuration

### Step 1: Run the Configuration Utility

1. Launch the Renegade configuration program:
   ```cmd
   RGCONFIG.EXE
   ```

2. Set up basic system parameters:
   - BBS Name
   - SysOp Name and Handle
   - System Location
   - Modem/Telnet Settings

### Step 2: Configure Communication Settings

**For Modem Operation:**
- Configure COM port settings
- Set modem initialization strings
- Configure connection speeds

**For Telnet Operation:**
- Configure TCP/IP port (default: 23 or 2323)
- Set maximum connections
- Configure firewall/router port forwarding

### Step 3: Set Up File Areas

1. Create directory structure:
   ```
   C:\RG119\
     ├── DATA\      (System data files)
     ├── LOGS\      (System logs)
     ├── MSGS\      (Message bases)
     ├── FILES\     (File areas)
     └── TEMP\      (Temporary files)
   ```

2. Define file areas in the configuration:
   - Set file area names
   - Assign directories
   - Configure upload/download ratios

### Step 4: Set Up Message Areas

1. Create message bases:
   - Local message areas
   - Network echo areas (if using FidoNet)
   - Configure message retention policies

2. Configure message settings:
   - Anonymous posting rules
   - Moderator assignments
   - Networked vs. local areas

### Step 5: Create User Levels

Define security levels and access rights:
- **Level 10-30**: Basic users
- **Level 40-60**: Validated users
- **Level 70-90**: Privileged users
- **Level 100+**: Co-SysOps
- **Level 255**: SysOp

## First Run

### Starting the BBS

1. **Launch the BBS**
   ```cmd
   RG.EXE
   ```

2. **Monitor the Waiting for Call (WFC) Screen**
   - System status
   - Last caller information
   - Node activity
   - System statistics

3. **Local Login (For Testing)**
   - Press **Alt-L** for local login
   - Create your SysOp account
   - Test basic functionality

### Testing Core Functions

Verify the following features work correctly:

- [ ] User login and account creation
- [ ] Message reading and posting
- [ ] File listing and downloading
- [ ] Door game launching
- [ ] User statistics display
- [ ] SysOp functions and utilities

## Network Configuration (Optional)

### Setting Up for Telnet Access

1. **Configure Telnet Settings**
   - Set listening port (23 or higher for non-privileged)
   - Enable multi-node if desired
   - Configure connection timeout

2. **Firewall Configuration**
   ```
   Open incoming port in Windows Firewall
   Forward port in router to BBS machine
   ```

3. **Test Connectivity**
   ```cmd
   telnet localhost 2323
   ```

### FidoNet Configuration (Advanced)

If connecting to FidoNet or similar networks:

1. Obtain network address
2. Configure mailer software
3. Set up message tosser
4. Configure network routing

## Next Steps

Now that your BBS is running:

1. **Customize Your BBS**
   - Edit ANSI screens
   - Configure menus
   - Add door games
   - Create file areas

2. **Read the User Guide**
   - See [User Guide](User-Guide) for daily operation

3. **Explore Advanced Features**
   - Review [Features](Features) for capabilities
   - Check [Technical Details](Technical-Details) for internals

4. **Join the Community**
   - Connect with other Renegade sysops
   - Share experiences and custom modifications

## Quick Reference

### Essential Hotkeys (WFC Screen)

- **Alt-L**: Local login
- **Alt-X**: Exit to DOS
- **Alt-H**: Hangup current caller
- **Alt-C**: Enter chat mode
- **Alt-M**: Force caller to Main Menu
- **Alt-E**: Enter full-screen editor

### Important Files

- **RG.EXE**: Main BBS executable
- **STATUS.DAT**: System status and statistics
- **USER.LST**: User account database
- **BOARDS.DAT**: Message area configuration
- **PROTOCOL.DAT**: Transfer protocol settings

### Default Directories

```
DATA\     - System configuration and data files
MSGS\     - Message base files
FILES\    - File storage areas
LOGS\     - System and caller logs
TEMP\     - Temporary upload and download area
```

## Troubleshooting Installation

If you encounter issues during setup, see the [Troubleshooting](Troubleshooting) page for common problems and solutions.

## Support

For additional help:
- Review the [Troubleshooting](Troubleshooting) guide
- Check the GitHub Issues page
- Consult the [Development](Development) page for technical details

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
