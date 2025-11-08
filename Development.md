# Development Guide

This guide covers building RG119SRC from source, understanding the codebase, contributing to the project, and developing custom modifications.

## Development Environment Setup

### Required Tools

#### Pascal Compilers

**Borland Pascal 7.0:**
- Classic DOS-era compiler
- Excellent code generation
- Limited to 640KB DOS memory
- Download: Archive sites or abandonware repositories

**Virtual Pascal 2.1:**
- Free 32-bit Pascal compiler
- Native Win32 support
- Compatible with Borland Pascal syntax
- Download: [VP Community Sites]

**Free Pascal 3.x:**
- Modern, actively maintained
- Cross-platform support
- Borland Pascal compatibility mode
- Download: https://www.freepascal.org/

#### Additional Tools

**Essential:**
- Git - Version control
- Text editor (VS Code, Notepad++, etc.)
- Windows SDK (for Win32 API references)
- Debugger (built into compiler or external)

**Recommended:**
- Hex editor (for data file analysis)
- ANSI art editor (TheDraw, PabloDraw)
- Diff tool (Beyond Compare, WinMerge)
- File comparison utilities

### Environment Configuration

**Set Up Build Environment:**

1. **Install Compiler**
   ```cmd
   # Example for Virtual Pascal
   Extract VP to C:\VP
   Add C:\VP\BIN to PATH
   ```

2. **Clone Repository**
   ```bash
   git clone https://github.com/fluhartyml/RG119SRC.git
   cd RG119SRC
   ```

3. **Configure Compiler Settings**

   **Borland Pascal (BPC.CFG):**
   ```
   -M           ; Make mode
   -B           ; Build all
   -$A+         ; Word alignment
   -$D+         ; Debug information
   -$L+         ; Local symbols
   ```

   **Virtual Pascal (VPC.CFG):**
   ```
   -B           ; Build all
   -DWIN32      ; Win32 target
   -$G+         ; Generate 80286+ code
   -$D+         ; Debug information
   ```

## Building from Source

### Quick Build

**Using Borland Pascal:**
```cmd
BUILDBP.CMD
```

**Using Virtual Pascal:**
```cmd
BUILDVP.CMD
```

### Manual Build Process

**Step-by-Step Compilation:**

1. **Set Compiler Paths**
   ```cmd
   SET PATH=C:\VP\BIN;%PATH%
   SET VPC_ROOT=C:\VP
   ```

2. **Compile Main Units**
   ```cmd
   vpc -B COMMON.PAS
   vpc -B MAIL0.PAS
   vpc -B MAIL1.PAS
   # ... continue for all units
   ```

3. **Link Executable**
   ```cmd
   vpc -B RG.PAS
   ```

4. **Copy to Runtime Directory**
   ```cmd
   COPY RG.EXE C:\RG119\
   ```

### Build Configuration

**Compiler Directives:**

```pascal
{$IFDEF WIN32}
  // Win32-specific code
{$ELSE}
  // DOS-specific code
{$ENDIF}

{$IFDEF DEBUG}
  // Debug logging and assertions
{$ENDIF}

{$I-}  // I/O error checking off
{$R-}  // Range checking off (production)
{$R+}  // Range checking on (debug)
```

### Build Scripts

**BUILDBP.CMD Analysis:**
```batch
@ECHO OFF
REM Borland Pascal 7.0 Build Script

REM Set environment
SET BPC=C:\BP\BIN\BPC.EXE

REM Compile units
%BPC% COMMON.PAS
%BPC% MAIL0.PAS
%BPC% MAIL1.PAS
%BPC% MAIL2.PAS
# ... additional units

REM Compile main program
%BPC% RG.PAS

ECHO Build complete!
```

**BUILDVP.CMD Analysis:**
```batch
@ECHO OFF
REM Virtual Pascal Build Script

REM Set environment
SET VPC=C:\VP\BIN\VPC.EXE

REM Build all with dependencies
%VPC% -B RG.PAS

ECHO Build complete!
```

## Codebase Architecture

### Source Structure

```
RG119SRC/
├── SOURCE/
│   ├── RG.PAS          - Main program entry point
│   ├── COMMON.PAS      - Common definitions and utilities
│   ├── MAIL0.PAS       - Message system core
│   ├── MAIL1.PAS       - Message reading functions
│   ├── MAIL2.PAS       - Message posting functions
│   ├── MAIL3.PAS       - Message management
│   ├── MAIL4.PAS       - Network mail processing
│   ├── FILE0.PAS       - File system core
│   ├── FILE1.PAS       - File listing functions
│   ├── FILE2.PAS       - Upload/download functions
│   ├── FILE3.PAS       - File management
│   ├── DOORS.PAS       - Door game interface
│   ├── MENUS.PAS       - Menu system
│   ├── SYSOP.PAS       - SysOp functions
│   ├── NEWUSER.PAS     - New user registration
│   ├── LOGON.PAS       - Login/logoff procedures
│   ├── MISC1.PAS       - Miscellaneous utilities
│   ├── MISC2.PAS       - Additional utilities
│   ├── COMM.PAS        - Communication routines
│   ├── CRT.PAS         - Screen handling
│   └── ... (additional units)
├── BPC.CFG             - Borland Pascal config
├── VPC.CFG             - Virtual Pascal config
├── BUILDBP.CMD         - BP build script
├── BUILDVP.CMD         - VP build script
├── COPYEXEBP.CMD       - BP executable copy script
├── COPYEXEVP.CMD       - VP executable copy script
└── COMPILE.TXT         - Compilation notes
```

### Key Modules

#### COMMON.PAS
**Purpose**: Shared definitions, types, and constants

**Key Components:**
```pascal
type
  AStr = String[255];           // ANSI string
  STR80 = String[80];           // 80-char string

const
  MaxUsers = 65535;             // Maximum user count
  MaxMsgs = 32767;              // Maximum messages

var
  ThisUser: UserRecordType;     // Current user
  SysOpAvailable: Boolean;      // SysOp status
```

#### MAIL0.PAS - MAIL4.PAS
**Purpose**: Message system implementation

**Module Breakdown:**
- **MAIL0**: Core message data structures
- **MAIL1**: Message reading and display
- **MAIL2**: Message posting and editing
- **MAIL3**: Message base management
- **MAIL4**: Network mail processing (FidoNet)

#### FILE0.PAS - FILE3.PAS
**Purpose**: File transfer and management

**Module Breakdown:**
- **FILE0**: File data structures
- **FILE1**: File listing and searching
- **FILE2**: Upload/download protocols
- **FILE3**: File area management

#### DOORS.PAS
**Purpose**: Door game interface

**Key Functions:**
```pascal
procedure ExecuteDoor(DoorNum: Integer);
procedure CreateDropFile(DropType: Integer);
procedure CleanupAfterDoor;
```

### Data Structures

#### User Record
```pascal
type
  UserRecord = record
    Name: String[30];           // User's real name
    Handle: String[30];         // User's handle/alias
    Password: String[20];       // Encrypted password
    RealName: String[30];       // Verification name
    Street: String[30];         // Address
    CityState: String[30];      // City, State
    ZipCode: String[10];        // ZIP code
    Computer: String[30];       // Computer type
    Occupation: String[30];     // Occupation

    Sex: Char;                  // M/F
    Age: Byte;                  // Age

    SecurityLevel: Byte;        // 0-255
    Uploads: Integer;           // Total uploads
    Downloads: Integer;         // Total downloads
    UploadK: LongInt;           // KB uploaded
    DownloadK: LongInt;         // KB downloaded

    TimeLeft: Integer;          // Minutes remaining
    TimeBanked: Integer;        // Time bank balance

    LastOn: LongInt;            // Last call date/time
    TotalCalls: Integer;        // Total calls

    // ... additional fields
  end;
```

#### Message Header
```pascal
type
  MessageHeader = record
    MsgNum: Integer;            // Message number
    ReplyTo: Integer;           // Reply to msg number
    ToUser: String[30];         // Recipient
    FromUser: String[30];       // Sender
    Subject: String[60];        // Subject line
    DateTime: LongInt;          // Timestamp

    Attribute: Byte;            // Message attributes
    NetAttribute: Byte;         // Network attributes

    // Network addressing
    DestAddr: String[20];       // Destination address
    OrigAddr: String[20];       // Origin address

    // ... additional fields
  end;
```

#### File Entry
```pascal
type
  FileEntry = record
    FileName: String[12];       // 8.3 filename
    Description: String[60];    // Short description
    ExtDesc: Array[1..5] of String[80]; // Extended desc

    Size: LongInt;              // File size in bytes
    DateTime: LongInt;          // Upload date/time
    Uploader: String[30];       // Who uploaded

    Downloads: Integer;         // Download count
    Rating: Integer;            // User rating

    // ... additional fields
  end;
```

## Porting from DOS to Win32

### Key Challenges

#### 1. Assembly Language Code
**Problem**: DOS-specific ASM code won't run on Win32

**Solution**: Replace with Win32 API calls
```pascal
// DOS ASM version
asm
  mov ah, 09h
  int 21h
end;

// Win32 replacement
{$IFDEF WIN32}
  WriteConsole(StdOut, @Buffer, Length, BytesWritten, nil);
{$ENDIF}
```

#### 2. Data Type Sizes
**Problem**: INTEGER changed from 16-bit to 32-bit in Win32

**Conversion Strategy:**
```pascal
// Old DOS code
var
  Counter: Integer;  // 16-bit in DOS

// Win32 conversion
var
  Counter: SmallInt;  // Explicitly 16-bit
  // or
  Counter: Integer;   // 32-bit, if larger range needed
```

**Type Mapping:**
| DOS Type | Size | Win32 Type | Size |
|----------|------|------------|------|
| INTEGER | 16-bit | SMALLINT | 16-bit |
| WORD | 16-bit | SMALLWORD | 16-bit |
| INTEGER | - | INTEGER | 32-bit |
| LONGINT | 32-bit | LONGINT | 32-bit |

#### 3. File I/O
**Problem**: DOS file I/O semantics differ from Win32

**Issues Addressed:**
```pascal
// FindFirst attribute handling
// DOS version
FindFirst('*.*', $3F, DirInfo);

// Win32 version - different attribute constants
FindFirst('*.*', faAnyFile, DirInfo);

// FileMode handling
// DOS: 0=read, 1=write, 2=read/write
// Win32: Different constants
{$IFDEF WIN32}
  FileMode := fmOpenRead or fmShareDenyNone;
{$ELSE}
  FileMode := 0;
{$ENDIF}
```

#### 4. Memory Model
**Problem**: DOS segmented memory vs. Win32 flat memory

**DOS:**
- Segmented architecture
- 64KB segments
- Near/Far pointers

**Win32:**
- Flat memory model
- 32-bit address space
- No near/far distinction

### Completed Port Tasks

According to project status:

1. **ASM Block Conversion** ✓
   - Replaced DOS interrupts with Win32 API
   - Converted inline assembly to Pascal
   - Added conditional compilation

2. **Type Conversions** ✓
   - WORD → SMALLWORD
   - INTEGER → SMALLINT (where 16-bit needed)
   - Maintained compatibility

3. **FindFirst Attributes** ✓
   - Corrected attribute parameters
   - Added Win32-specific file attributes
   - Tested on Win32 platform

4. **FileMode Investigation** ✓
   - Analyzed usage patterns
   - Implemented Win32 equivalents
   - Documented changes

### Outstanding Port Tasks

1. **FOR Loop Variable Scope**
   - Issue: BP vs VP handle loop variable scope differently
   - Status: Needs correction for cross-compiler compatibility

2. **Untyped File I/O**
   - Issue: Reading Words/Integers from untyped files
   - Status: Requires proper type handling in Win32

### Porting Guidelines

**When Porting Code:**

1. **Identify Platform-Specific Code**
   ```pascal
   {$IFDEF WIN32}
     // Win32 implementation
   {$ELSE}
     // DOS implementation
   {$ENDIF}
   ```

2. **Test Thoroughly**
   - Unit tests for critical functions
   - Integration testing
   - Regression testing

3. **Document Changes**
   - Comment why changes were made
   - Note original behavior
   - Reference Win32 API documentation

4. **Maintain Compatibility**
   - Keep DOS version functional if possible
   - Use conditional compilation
   - Don't break existing features

## Contributing to the Project

### Getting Started

1. **Fork the Repository**
   ```bash
   # On GitHub: Click "Fork" button
   git clone https://github.com/YOUR_USERNAME/RG119SRC.git
   cd RG119SRC
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/my-new-feature
   ```

3. **Make Changes**
   - Follow coding standards
   - Add comments
   - Test thoroughly

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "Add feature: Description of changes"
   ```

5. **Push to Fork**
   ```bash
   git push origin feature/my-new-feature
   ```

6. **Create Pull Request**
   - Go to GitHub
   - Click "New Pull Request"
   - Describe changes in detail
   - Reference any related issues

### Coding Standards

#### Pascal Style Guide

**Naming Conventions:**
```pascal
// Constants: ALL_CAPS
const
  MAX_USERS = 65535;
  DEFAULT_TIMEOUT = 300;

// Types: PascalCase
type
  UserRecordType = record
    // ...
  end;

// Variables: camelCase or PascalCase (be consistent)
var
  CurrentUser: UserRecordType;
  messageCount: Integer;

// Procedures/Functions: PascalCase
procedure ProcessUserLogin(UserName: String);
function GetMessageCount: Integer;
```

**Code Formatting:**
```pascal
// Indentation: 2 spaces
procedure Example;
var
  I: Integer;
begin
  for I := 1 to 10 do
  begin
    // Code here
    if I mod 2 = 0 then
    begin
      WriteLn('Even');
    end
    else
    begin
      WriteLn('Odd');
    end;
  end;
end;
```

**Comments:**
```pascal
{
  Purpose: Brief description of unit/procedure
  Author: Your Name
  Date: YYYY-MM-DD
  Notes: Any important information
}

// Single-line comment for brief explanations

{*
  Multi-line comment for detailed
  explanations of complex logic
*}
```

#### Best Practices

1. **Error Handling**
   ```pascal
   {$I-}  // Disable I/O checking
   Reset(F);
   {$I+}  // Enable I/O checking
   if IOResult <> 0 then
   begin
     // Handle error
     WriteLn('Error opening file');
     Exit;
   end;
   ```

2. **Resource Management**
   ```pascal
   procedure SafeFileOperation;
   var
     F: File;
   begin
     Assign(F, 'data.dat');
     {$I-}
     Reset(F);
     {$I+}
     if IOResult = 0 then
     begin
       try
         // File operations
       finally
         Close(F);  // Always close
       end;
     end;
   end;
   ```

3. **Magic Numbers**
   ```pascal
   // Bad
   if SecurityLevel >= 50 then

   // Good
   const
     MIN_VALIDATED_LEVEL = 50;
   if SecurityLevel >= MIN_VALIDATED_LEVEL then
   ```

### Testing

#### Unit Testing

**Create Test Cases:**
```pascal
program TestMailSystem;

procedure TestMessagePosting;
var
  Success: Boolean;
begin
  Success := PostMessage('Test User', 'Test Subject', 'Test Body');
  if Success then
    WriteLn('PASS: Message posting')
  else
    WriteLn('FAIL: Message posting');
end;

begin
  TestMessagePosting;
  // Additional tests...
end.
```

#### Integration Testing

**Test Scenarios:**
1. New user registration flow
2. Message post → read → reply
3. File upload → validation → download
4. Door game execution
5. SysOp functions

#### Regression Testing

**Before Release:**
- Test all major features
- Verify DOS compatibility (if maintained)
- Check Win32 functionality
- Test on different Windows versions
- Validate data file compatibility

### Documentation

**Code Documentation:**
```pascal
{
  Unit: MAIL0
  Purpose: Core message system functionality

  Dependencies:
    - COMMON: Common types and definitions
    - FILE0: File I/O routines

  Public Functions:
    - ReadMessage: Reads and displays a message
    - PostMessage: Creates a new message
    - DeleteMessage: Marks message for deletion

  Notes:
    - Message numbers start at 1
    - Deleted messages are marked, not removed
    - Use PackMessages to reclaim space
}
```

**Change Documentation:**
- Update COMPILE.TXT with build changes
- Document API changes
- Note breaking changes clearly
- Update wiki pages

### Pull Request Guidelines

**PR Title Format:**
```
[Type] Brief description

Types:
  Feature: New functionality
  Fix: Bug fix
  Refactor: Code improvement
  Docs: Documentation update
  Test: Test additions/changes
```

**PR Description Template:**
```markdown
## Description
Brief overview of changes

## Changes Made
- Item 1
- Item 2

## Testing
How changes were tested

## Screenshots (if applicable)
[Images]

## Related Issues
Closes #123
```

## Custom Modifications

### Adding Custom Features

#### Example: Custom User Field

**1. Modify Data Structure (COMMON.PAS)**
```pascal
type
  UserRecord = record
    // ... existing fields
    CustomField: String[50];  // New field
  end;
```

**2. Update File I/O (Multiple Units)**
```pascal
procedure ReadUser(var U: UserRecord);
begin
  // ... read existing fields
  BlockRead(F, U.CustomField, SizeOf(U.CustomField));
end;

procedure WriteUser(var U: UserRecord);
begin
  // ... write existing fields
  BlockWrite(F, U.CustomField, SizeOf(U.CustomField));
end;
```

**3. Add User Interface (SYSOP.PAS or NEWUSER.PAS)**
```pascal
procedure EditCustomField;
var
  Input: String;
begin
  WriteLn('Enter custom field: ');
  ReadLn(Input);
  ThisUser.CustomField := Input;
end;
```

### Creating Custom Doors

**Door Template:**
```pascal
program MyDoor;

uses
  DOS, CRT;

type
  DoorSysType = record
    ComPort: String[4];
    BaudRate: LongInt;
    UserName: String[30];
    // ... additional fields
  end;

var
  Door: DoorSysType;

procedure ReadDoorSys;
var
  F: Text;
begin
  Assign(F, 'DOOR.SYS');
  Reset(F);
  // Parse DOOR.SYS format
  ReadLn(F, Door.ComPort);
  ReadLn(F, Door.BaudRate);
  // ... read remaining fields
  Close(F);
end;

procedure MainGame;
begin
  ClrScr;
  WriteLn('Welcome to My Door Game!');
  WriteLn('User: ', Door.UserName);
  // Game logic here
end;

begin
  ReadDoorSys;
  MainGame;
end.
```

### Modifying Existing Features

**Best Practices:**
1. Create backup before modifying
2. Document original behavior
3. Test thoroughly
4. Consider configuration option vs. hardcoding
5. Maintain upgrade path

## Debugging

### Debugging Techniques

**Compile with Debug Info:**
```pascal
{$D+}  // Debug information
{$L+}  // Local symbols
{$Y+}  // Symbol reference info
```

**Trace Logging:**
```pascal
var
  DebugLog: Text;

procedure DebugWrite(Msg: String);
begin
  Assign(DebugLog, 'DEBUG.LOG');
  Append(DebugLog);
  WriteLn(DebugLog, DateTimeToStr(Now), ': ', Msg);
  Close(DebugLog);
end;
```

**Breakpoint Simulation:**
```pascal
procedure CheckPoint(Location: String);
begin
  WriteLn('Checkpoint: ', Location);
  WriteLn('Press any key to continue...');
  ReadKey;
end;
```

### Common Issues

**Issue: Stack Overflow**
```pascal
// Increase stack size
{$M 16384,0,655360}  // Stack, MinHeap, MaxHeap
```

**Issue: File Corruption**
```pascal
// Always use try-finally for files
try
  Reset(F);
  // Operations
finally
  Close(F);
end;
```

**Issue: Memory Leaks**
```pascal
// Always dispose of allocated memory
New(P);
try
  // Use pointer
finally
  Dispose(P);
end;
```

## Advanced Topics

### Compiler Differences

**Borland Pascal vs. Virtual Pascal:**

| Feature | BP | VP |
|---------|----|----|
| Target | DOS | Win32 |
| Integer Size | 16-bit | 32-bit |
| String Type | ShortString | ShortString/AnsiString |
| RTL | DOS RTL | Win32 RTL |
| ASM Syntax | Intel | Intel |

### Win32 API Integration

**Using Win32 APIs:**
```pascal
{$IFDEF WIN32}
uses
  Windows;

function GetConsoleInput: String;
var
  Buffer: Array[0..255] of Char;
  CharsRead: DWORD;
begin
  ReadConsole(GetStdHandle(STD_INPUT_HANDLE),
              @Buffer, 255, CharsRead, nil);
  Result := Buffer;
end;
{$ENDIF}
```

### Performance Optimization

**Optimization Techniques:**
1. Use appropriate data structures
2. Minimize disk I/O
3. Cache frequently accessed data
4. Use buffered file operations
5. Optimize inner loops

**Example:**
```pascal
// Slow: Reading record by record
while not EOF(F) do
begin
  Read(F, Rec);
  Process(Rec);
end;

// Fast: Block reading
BlockRead(F, Buffer, BufSize, NumRead);
for I := 0 to NumRead - 1 do
  Process(Buffer[I]);
```

## Project Roadmap

### Completed
- ASM to Win32 conversion
- Type safety improvements
- Basic Win32 compatibility

### In Progress
- FOR loop variable scope fixes
- Untyped file I/O improvements
- Cross-compiler testing

### Planned
- Full Free Pascal support
- Enhanced error handling
- Performance optimizations
- Modern authentication options
- Extended Unicode support

## Resources

### Documentation
- [Borland Pascal Language Guide](link)
- [Virtual Pascal Documentation](link)
- [Win32 API Reference](https://docs.microsoft.com/en-us/windows/win32/)
- [Free Pascal Documentation](https://www.freepascal.org/docs.html)

### Communities
- GitHub Issues: Bug reports and discussions
- BBS communities: Connect with sysops
- Pascal programming forums

### Tools
- TheDraw: ANSI art editor
- PabloDraw: Modern ANSI editor
- HxD: Hex editor for data files
- WinMerge: File comparison

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
