# Technical Details

This document provides in-depth technical information about the RG119SRC architecture, file formats, protocols, and implementation details.

## System Architecture

### Overview

Renegade BBS v1.19 follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│              User Interface Layer               │
│  (ANSI Display, Menu System, Input Handling)   │
└─────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────┐
│           Application Logic Layer               │
│  (Message, File, Door, User Management)        │
└─────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────┐
│            Data Access Layer                    │
│  (Database, File I/O, Network I/O)             │
└─────────────────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────┐
│            Communication Layer                  │
│  (Serial/Modem, TCP/IP, Win32 API)             │
└─────────────────────────────────────────────────┘
```

### Module Dependencies

```
RG.PAS (Main Program)
  ├── COMMON.PAS (Shared types and definitions)
  │
  ├── LOGON.PAS (Login/Logout)
  │   ├── NEWUSER.PAS (Registration)
  │   └── MISC1.PAS (Utilities)
  │
  ├── MENUS.PAS (Menu system)
  │   ├── MAIL0.PAS → MAIL4.PAS (Messages)
  │   ├── FILE0.PAS → FILE3.PAS (Files)
  │   ├── DOORS.PAS (Door games)
  │   └── SYSOP.PAS (SysOp functions)
  │
  ├── COMM.PAS (Communications)
  │   ├── Serial port handling
  │   └── Network/Telnet
  │
  └── CRT.PAS (Screen handling)
      ├── ANSI/ASCII output
      └── Color management
```

## Data Structures

### File Formats

#### User Database (USER.LST)

**Binary format, fixed-record structure:**

```pascal
type
  UserRecordType = packed record
    { Basic Information - 160 bytes }
    Name: String[35];              // Real name
    Handle: String[35];            // User handle/alias
    Password: String[15];          // Encrypted password
    RealName: String[35];          // Verification name

    { Contact Information - 110 bytes }
    Street: String[35];            // Street address
    CityState: String[30];         // City, State
    ZipCode: String[10];           // ZIP code
    Country: String[15];           // Country
    HomePhone: String[12];         // Home phone
    DataPhone: String[12];         // Data phone

    { Demographics - 65 bytes }
    Sex: Char;                     // M/F/U
    BirthDate: LongInt;            // Packed date
    Age: Byte;                     // Calculated age
    Computer: String[30];          // Computer type
    Occupation: String[30];        // Occupation

    { Security - 40 bytes }
    SecurityLevel: Byte;           // 0-255
    Flags: LongInt;                // Access flags bitfield
    AR: ARFlagType;                // Access restrictions
    AC: ACFlagType;                // Access capabilities
    Expiration: LongInt;           // Expiration date

    { Statistics - 80 bytes }
    LastOn: LongInt;               // Last call timestamp
    FirstOn: LongInt;              // First call timestamp
    TotalCalls: Integer;           // Number of calls
    TotalTime: LongInt;            // Total minutes online

    PostCount: Integer;            // Messages posted
    EmailCount: Integer;           // Emails sent
    FeedbackCount: Integer;        // Feedback sent

    Uploads: Integer;              // Files uploaded
    Downloads: Integer;            // Files downloaded
    UploadK: LongInt;              // KB uploaded
    DownloadK: LongInt;            // KB downloaded
    UploadCredit: LongInt;         // Upload credit balance

    { Time - 20 bytes }
    TimeLeft: Integer;             // Minutes remaining today
    TimeToday: Integer;            // Minutes used today
    TimeBanked: Integer;           // Time bank balance
    TimePerDay: Integer;           // Daily time limit
    TimePerCall: Integer;          // Per-call time limit

    { Configuration - 30 bytes }
    DateFormat: Byte;              // Date display format
    Language: Byte;                // Language selection
    ColorSet: Byte;                // Color scheme

    Attr: Byte;                    // Attribute flags:
      { Bit 0: ANSI graphics
        Bit 1: Color
        Bit 2: Music
        Bit 3: Screen pause
        Bit 4: Screen clear
        Bit 5: Expert mode
        Bit 6: Auto-message scan
        Bit 7: New file scan }

    { SysOp Notes - 80 bytes }
    Note: String[79];              // SysOp note about user

    { Reserved - 100 bytes }
    Reserved: Array[1..100] of Byte;

  end; { Total: ~750 bytes per user record }
```

**File Layout:**
```
Offset 0:      User Record #1
Offset 750:    User Record #2
Offset 1500:   User Record #3
...
```

#### Message Header Format (*.MSG)

**Variable-length format:**

```pascal
type
  MessageHeaderType = packed record
    { Header Identification - 4 bytes }
    Signature: Array[1..2] of Char;  // 'RG' signature
    Version: Byte;                    // Format version
    Attribute: Byte;                  // Message attributes

    { Message Identification - 8 bytes }
    MsgNum: Integer;                  // Message number in area
    ReplyTo: Integer;                 // Reply to msg number
    ReplyFrom: Integer;               // Reply from msg number
    ThreadNext: Integer;              // Next in thread

    { Addressing - 120 bytes }
    ToUser: String[35];               // Recipient name
    FromUser: String[35];             // Sender name
    Subject: String[60];              // Subject line

    { Network Addressing - 50 bytes }
    DestZone: Word;                   // Dest FidoNet zone
    DestNet: Word;                    // Dest FidoNet net
    DestNode: Word;                   // Dest FidoNet node
    DestPoint: Word;                  // Dest FidoNet point

    OrigZone: Word;                   // Origin zone
    OrigNet: Word;                    // Origin net
    OrigNode: Word;                   // Origin node
    OrigPoint: Word;                  // Origin point

    { Timestamp - 8 bytes }
    DateTime: LongInt;                // Unix timestamp
    RecvDate: LongInt;                // Received timestamp

    { Message Text - variable }
    TextLength: LongInt;              // Length of text
    // Text follows header

    { Footer - 4 bytes }
    Checksum: LongInt;                // CRC32 checksum

  end;
```

**Attribute Flags:**
```
Bit 0: Private message
Bit 1: Crash (priority mail)
Bit 2: Received
Bit 3: Sent
Bit 4: File attached
Bit 5: In transit
Bit 6: Orphan (no reply-to)
Bit 7: Kill/Sent (delete after sending)
```

#### File Entry Format (FILES.DAT)

```pascal
type
  FileEntryType = packed record
    { File Identification - 65 bytes }
    FileName: String[12];          // 8.3 filename
    Description: String[50];       // Short description

    { Extended Description - 400 bytes }
    ExtDescLines: Byte;            // Number of ext desc lines
    ExtDesc: Array[1..5] of String[79];  // Extended description

    { File Information - 30 bytes }
    Size: LongInt;                 // File size in bytes
    DateTime: LongInt;             // Upload date/time
    UploadedBy: String[35];        // Uploader name

    { Statistics - 20 bytes }
    Downloads: Integer;            // Download count
    LastDownload: LongInt;         // Last download date
    Rating: Integer;               // Average rating (0-100)
    RatingCount: Integer;          // Number of ratings
    TimesRated: Integer;           // Rating submissions

    { Security - 10 bytes }
    SecurityLevel: Byte;           // Minimum security
    Flags: Byte;                   // File flags
      { Bit 0: Free file (no ratio)
        Bit 1: Offline (CD-ROM)
        Bit 2: Validated
        Bit 3: Adult content
        Bit 4: Unavailable
        Bit 5-7: Reserved }

    { Categorization - 35 bytes }
    Category: String[20];          // File category
    Keywords: String[50];          // Search keywords

    { Reserved - 50 bytes }
    Reserved: Array[1..50] of Byte;

  end; { Total: ~610 bytes per file }
```

### Index Structures

#### User Name Index (USERNAME.IDX)

**For fast user lookup:**

```pascal
type
  UserIndexEntry = packed record
    UserName: String[35];          // Searchable name
    UserNumber: Integer;           // Record number in USER.LST
    NameHash: LongInt;             // Quick comparison hash
  end;

// Sorted alphabetically by UserName
// Binary search for O(log n) lookup
```

#### Message Index (MSGIDX.DAT)

**For message base navigation:**

```pascal
type
  MessageIndexEntry = packed record
    MsgNum: Integer;               // Message number
    FileOffset: LongInt;           // Offset in .MSG file
    FromUser: String[35];          // Sender (for filtering)
    ToUser: String[35];            // Recipient (for filtering)
    Subject: String[60];           // Subject (for search)
    DateTime: LongInt;             // Timestamp (for sorting)
    Attribute: Byte;               // Quick attribute check
    ThreadID: Integer;             // Thread identifier
    ReplyTo: Integer;              // Link to parent
    ReplyCount: Integer;           // Number of replies
  end;
```

## Communication Protocols

### Serial Communication

**DOS vs Win32 Implementation:**

```pascal
{$IFDEF MSDOS}
  // Direct port I/O
  asm
    mov dx, ComPort
    in al, dx
  end;
{$ELSE}
  // Win32 API
  ReadFile(ComHandle, Buffer, Size, BytesRead, nil);
{$ENDIF}
```

**Fossil Driver Support:**

```pascal
// Fossil driver interface (DOOR.SYS compatible)
const
  FOSSIL_INIT = $04;
  FOSSIL_DEINIT = $05;
  FOSSIL_WRITE = $0B;
  FOSSIL_READ = $0C;

procedure FossilInit;
begin
  {$IFDEF MSDOS}
  asm
    mov ah, FOSSIL_INIT
    mov dx, 0  // COM1
    int 14h
  end;
  {$ELSE}
  // Win32 emulation via virtual fossil
  InitWin32Fossil;
  {$ENDIF}
end;
```

### Telnet Protocol

**Basic Implementation:**

```pascal
const
  // Telnet commands
  IAC  = 255;  // Interpret As Command
  DONT = 254;  // Don't use option
  DO   = 253;  // Do use option
  WONT = 252;  // Won't use option
  WILL = 251;  // Will use option

  // Telnet options
  ECHO = 1;    // Echo
  SGA  = 3;    // Suppress Go Ahead
  TERM = 24;   // Terminal Type
  NAWS = 31;   // Negotiate About Window Size

procedure HandleTelnetCommand(Cmd, Option: Byte);
begin
  case Cmd of
    WILL: begin
      // Client will use option
      case Option of
        ECHO: SendTelnetDont(ECHO);  // Server handles echo
        SGA:  SendTelnetDo(SGA);     // Accept suppress go-ahead
        TERM: SendTelnetDo(TERM);    // Request terminal type
      end;
    end;

    WONT: begin
      // Client won't use option
    end;

    DO: begin
      // Client requests we use option
      case Option of
        ECHO: SendTelnetWill(ECHO);  // We will echo
        SGA:  SendTelnetWill(SGA);   // We will suppress go-ahead
      end;
    end;

    DONT: begin
      // Client requests we don't use option
    end;
  end;
end;
```

### File Transfer Protocols

#### ZMODEM Implementation

**State Machine:**

```
┌─────────────┐
│    IDLE     │
└──────┬──────┘
       │
       ↓
┌─────────────┐     ┌──────────────┐
│  Send ZRQINIT│────→│ Recv ZRINIT  │
└─────────────┘     └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │  Send ZFILE  │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │ Recv ZRPOS   │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │  Send ZDATA  │◄──┐
                    └──────┬───────┘   │
                           │           │
                           ↓           │
                    ┌──────────────┐   │
                    │ Recv ZACK    │───┘
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │  Send ZEOF   │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │ Recv ZRINIT  │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │  Send ZFIN   │
                    └──────┬───────┘
                           │
                           ↓
                    ┌──────────────┐
                    │    DONE      │
                    └──────────────┘
```

**Packet Structure:**

```pascal
type
  ZModemHeader = packed record
    Signature: Array[1..4] of Char;  // "**\x18"
    FrameType: Byte;                  // ZRQINIT, ZFILE, etc.
    Flags: Array[1..4] of Byte;      // Control flags
    CRC: Word;                        // CRC-16 checksum
  end;

  ZModemDataPacket = packed record
    Data: Array[1..1024] of Byte;    // Data block
    DataLength: Word;                 // Actual data length
    FrameEnd: Byte;                   // ZCRCW, ZCRCE, etc.
    CRC: LongInt;                     // CRC-32 checksum
  end;
```

## Network Mail (FidoNet)

### Packet Format

**Type 2 Packet Header:**

```pascal
type
  PacketHeaderType = packed record
    OrigNode: Word;                // Origin node
    DestNode: Word;                // Destination node
    Year: Word;                    // Year (1900+)
    Month: Word;                   // Month (0-11)
    Day: Word;                     // Day (1-31)
    Hour: Word;                    // Hour (0-23)
    Minute: Word;                  // Minute (0-59)
    Second: Word;                  // Second (0-59)
    Baud: Word;                    // Baud rate
    PacketType: Word;              // Version (2)
    OrigNet: Word;                 // Origin net
    DestNet: Word;                 // Destination net
    ProductCode: Byte;             // Product code
    SerialNo: Byte;                // Serial number
    Password: Array[1..8] of Char; // Packet password
    OrigZone: Word;                // Origin zone
    DestZone: Word;                // Destination zone
    AuxNet: Word;                  // Auxiliary net
    CWCopy: Word;                  // Capability word copy
    ProductRev: Byte;              // Product revision
    CapabilityWord: Word;          // Capability word
    OrigZone2: Word;               // Origin zone (dup)
    DestZone2: Word;               // Dest zone (dup)
    OrigPoint: Word;               // Origin point
    DestPoint: Word;               // Dest point
    ProdData: Array[1..4] of Byte; // Product-specific
  end;
```

**Packed Message:**

```pascal
type
  PackedMessageType = packed record
    PacketType: Word;              // 2 = message
    OrigNode: Word;                // Origin node
    DestNode: Word;                // Destination node
    OrigNet: Word;                 // Origin net
    DestNet: Word;                 // Destination net
    Attribute: Word;               // Message attributes
    Cost: Word;                    // Message cost
    DateTime: Array[1..20] of Char; // ASCII date/time
    ToUser: Array[1..36] of Char;  // Recipient (null-term)
    FromUser: Array[1..36] of Char; // Sender (null-term)
    Subject: Array[1..72] of Char; // Subject (null-term)
    // Message text follows (null-terminated)
  end;
```

### Control Lines (Kludges)

**Common Kludge Lines:**

```
^AMSGID: 1:234/567 12345678     - Unique message ID
^AREPLY: 1:234/567 87654321     - Reply to message ID
^AINTL 1:234/567 1:234/567      - International routing
^ATOPT 234/567                  - To point number
^AFMPT 234/567                  - From point number
^ATID: ABC123                   - Tosser ID
^APID: Renegade 1.19            - Program ID
^AFLAGS DIR CRA                 - Message flags
^APATH: 1:234/567 1234567890    - Message routing path
^ASEENBY: 234/567 234/568       - Seen-by routing info
```

## Door Interface

### DOOR.SYS Format

**Fixed-format ASCII file:**

```
Line 1:  COM Port (COM1, COM2, etc. or 0 for local)
Line 2:  Baud Rate (300-115200)
Line 3:  Parity (0=none, 1=odd, 2=even)
Line 4:  Node Number (1-255)
Line 5:  DTE Speed (locked port speed)
Line 6:  Screen Display (Y=on, N=off)
Line 7:  Printer Toggle (Y=on, N=off)
Line 8:  Page Bell (Y=on, N=off)
Line 9:  Caller Alarm (Y=on, N=off)
Line 10: User's Real Name
Line 11: User's Location (City, State)
Line 12: User's Home Phone (xxx-xxx-xxxx)
Line 13: User's Data Phone (xxx-xxx-xxxx)
Line 14: User's Password (encrypted)
Line 15: User's Security Level (0-255)
Line 16: User's Total Calls
Line 17: User's Last Call Date (MM/DD/YY)
Line 18: Seconds Remaining (for this call)
Line 19: Minutes Remaining (for this call)
Line 20: Graphics Mode (GR=ANSI, NG=ASCII, 7E=7-bit)
Line 21: Page Length (lines per screen)
Line 22: Expert Mode (Y/N)
Line 23: Conference Numbers (1,3,5,7,9)
Line 24: Conference Number User Joined From
Line 25: Expiration Date (MM/DD/YY)
Line 26: User Number (record number)
Line 27: Default Protocol (X, Y, Z, etc.)
Line 28: Total Uploads
Line 29: Total Downloads
Line 30: Daily Downloaded KB
Line 31: Daily Download Limit (KB)
Line 32: Birth Date (MM/DD/YY)
Line 33: Path to BBS (C:\RG119\)
Line 34: Path to GEN directory
Line 35: SysOp Name (full name)
Line 36: BBS Name
Line 37: Event Time (HH:MM)
Line 38: Error-Free Connection (Y/N)
Line 39: ANSI in NG mode (Y/N)
Line 40: Record Locking (Y/N)
Line 41: Default Color (0-15)
Line 42: Time Credits (minutes)
Line 43: Last New Files Scan Date (MM/DD/YY)
Line 44: Time of This Call (HH:MM)
Line 45: Last Call Date (MM/DD/YY)
Line 46: Maximum Daily Files
Line 47: Files Downloaded Today
Line 48: Total KB Uploaded
Line 49: Total KB Downloaded
Line 50: User Comment
Line 51: Total Doors Run
Line 52: Total Messages Posted
```

**Example DOOR.SYS:**
```
COM1
38400
8
1
115200
Y
N
Y
Y
John Doe
New York, NY
212-555-1234
212-555-5678
ENCRYPTED
50
125
11/07/25
3600
60
GR
23
Y
1,3,5,7
1
12/31/99
42
Z
150
89
5120
10240
01/15/80
C:\RG119\
C:\RG119\GEN\
SysOp Name
My BBS
02:00
Y
N
Y
7
30
11/01/25
14:30
11/06/25
25
5
25600
18432
First time here!
23
47
```

### DORINFO1.DEF Format

**Alternative drop file format:**

```
Line 1:  BBS Name
Line 2:  SysOp's First Name
Line 3:  SysOp's Last Name
Line 4:  COM Port (COM1-COM8, or 0 for local)
Line 5:  Baud Rate
Line 6:  Network Type (0=none, 1=Internet)
Line 7:  User's First Name
Line 8:  User's Last Name
Line 9:  User's Location
Line 10: ANSI (1=yes, 0=no)
Line 11: Security Level
Line 12: Minutes Remaining
Line 13: Fossil (1=yes, 0=no)
```

## Performance Optimization

### Caching Strategy

**Message Header Cache:**

```pascal
const
  CACHE_SIZE = 100;  // Most recent headers

type
  MessageCache = record
    Headers: Array[1..CACHE_SIZE] of MessageHeaderType;
    MsgNums: Array[1..CACHE_SIZE] of Integer;
    LastAccess: Array[1..CACHE_SIZE] of LongInt;
    Count: Integer;
  end;

var
  MsgCache: MessageCache;

function GetCachedHeader(MsgNum: Integer): PMessageHeaderType;
var
  I: Integer;
begin
  // Check cache first
  for I := 1 to MsgCache.Count do
  begin
    if MsgCache.MsgNums[I] = MsgNum then
    begin
      MsgCache.LastAccess[I] := GetTickCount;
      Result := @MsgCache.Headers[I];
      Exit;
    end;
  end;

  // Not in cache - load from disk
  LoadMessageHeader(MsgNum, Result);
  AddToCache(MsgNum, Result);
end;
```

### File I/O Optimization

**Buffered Reading:**

```pascal
const
  BUFFER_SIZE = 8192;  // 8KB buffer

type
  BufferedFile = record
    Handle: File;
    Buffer: Array[1..BUFFER_SIZE] of Byte;
    BufferPos: Integer;
    BufferSize: Integer;
    EOF: Boolean;
  end;

function BufferedRead(var F: BufferedFile;
                      var Data; Size: Integer): Boolean;
var
  BytesRead: Integer;
  P: ^Byte;
begin
  P := @Data;
  BytesRead := 0;

  while BytesRead < Size do
  begin
    // Refill buffer if empty
    if F.BufferPos >= F.BufferSize then
    begin
      BlockRead(F.Handle, F.Buffer, BUFFER_SIZE, F.BufferSize);
      F.BufferPos := 1;
      if F.BufferSize = 0 then
      begin
        F.EOF := True;
        Break;
      end;
    end;

    // Copy from buffer
    P^ := F.Buffer[F.BufferPos];
    Inc(P);
    Inc(F.BufferPos);
    Inc(BytesRead);
  end;

  Result := BytesRead = Size;
end;
```

### Index Optimization

**Binary Search:**

```pascal
function FindUserByName(Name: String): Integer;
var
  Low, High, Mid: Integer;
  Cmp: Integer;
begin
  Result := -1;  // Not found
  Low := 1;
  High := UserIndex.Count;

  while Low <= High do
  begin
    Mid := (Low + High) div 2;
    Cmp := CompareStr(UpperCase(Name),
                      UpperCase(UserIndex.Entries[Mid].UserName));

    if Cmp = 0 then
    begin
      Result := UserIndex.Entries[Mid].UserNumber;
      Exit;
    end
    else if Cmp < 0 then
      High := Mid - 1
    else
      Low := Mid + 1;
  end;
end;
```

## Security Implementation

### Password Encryption

**Simple XOR Cipher (Original):**

```pascal
const
  CRYPT_KEY: Array[1..8] of Byte = ($7A, $3F, $C2, $91,
                                     $5D, $E4, $28, $6B);

function EncryptPassword(Plain: String): String;
var
  I: Integer;
begin
  Result := Plain;
  for I := 1 to Length(Result) do
    Result[I] := Chr(Ord(Result[I]) xor CRYPT_KEY[(I-1) mod 8 + 1]);
end;

function DecryptPassword(Encrypted: String): String;
begin
  // XOR is symmetric
  Result := EncryptPassword(Encrypted);
end;
```

**Modern Upgrade (Recommended):**

```pascal
// Use stronger hashing for passwords
// SHA-256 or bcrypt recommended
// Store salt with hash
```

### Access Control

**Flag-Based Permissions:**

```pascal
type
  AccessFlags = set of (
    afMessage,      // Read messages
    afPost,         // Post messages
    afEmail,        // Send email
    afFiles,        // Access files
    afDownload,     // Download files
    afUpload,       // Upload files
    afDoors,        // Run doors
    afChat,         // Chat with sysop
    afValidate,     // Validate uploads
    afSysOp         // SysOp functions
  );

function CheckAccess(User: UserRecordType;
                     Required: AccessFlags): Boolean;
begin
  // Check if user has all required flags
  Result := Required <= GetUserFlags(User);
end;
```

## Memory Management

### DOS Memory Model

**Segmented Architecture:**

```
┌─────────────────┐ 0000:0000
│  Interrupt Vec  │
├─────────────────┤ 0000:0400
│  BIOS Data      │
├─────────────────┤ 0040:0000
│  DOS Data       │
├─────────────────┤ 0070:0000
│  Program Code   │
│  (RG.EXE)       │
├─────────────────┤ Variable
│  Stack          │
├─────────────────┤ Variable
│  Heap           │
├─────────────────┤ Variable
│  Free Memory    │
└─────────────────┘ A000:0000 (640KB)
```

### Win32 Memory Model

**Flat Memory Space:**

```
┌─────────────────┐ 0x00000000
│  Null Page      │
├─────────────────┤ 0x00010000
│  Program Code   │
│                 │
├─────────────────┤ Variable
│  Data           │
│                 │
├─────────────────┤ Variable
│  Heap           │
│  (grows up)     │
├─────────────────┤ Variable
│  ...            │
├─────────────────┤ Variable
│  Stack          │
│  (grows down)   │
├─────────────────┤ 0x7FFFFFFF
│  Kernel Space   │
└─────────────────┘ 0xFFFFFFFF
```

### Dynamic Memory

**Allocation Strategy:**

```pascal
type
  PMessageBuffer = ^TMessageBuffer;
  TMessageBuffer = array[1..32768] of Char;

var
  MsgBuf: PMessageBuffer;

procedure AllocateBuffer;
begin
  GetMem(MsgBuf, SizeOf(TMessageBuffer));
  if MsgBuf = nil then
    raise Exception.Create('Out of memory');
end;

procedure FreeBuffer;
begin
  if MsgBuf <> nil then
  begin
    FreeMem(MsgBuf, SizeOf(TMessageBuffer));
    MsgBuf := nil;
  end;
end;
```

## Multi-Node Coordination

### File Locking

**Record Locking:**

```pascal
{$I-}  // Disable I/O checking

function LockRecord(var F: File; RecNo: LongInt): Boolean;
begin
  Seek(F, RecNo);
  {$IFDEF WIN32}
  // Win32 file locking
  Result := LockFile(THandle(F), RecNo * RecordSize,
                     0, RecordSize, 0);
  {$ELSE}
  // DOS file sharing
  Result := IOResult = 0;
  {$ENDIF}
end;

function UnlockRecord(var F: File; RecNo: LongInt): Boolean;
begin
  {$IFDEF WIN32}
  Result := UnlockFile(THandle(F), RecNo * RecordSize,
                       0, RecordSize, 0);
  {$ELSE}
  Result := True;
  {$ENDIF}
end;

{$I+}  // Enable I/O checking
```

### Semaphore System

**Node Synchronization:**

```pascal
const
  SEM_PATH = 'DATA\SEMAPHORE\';

function CreateSemaphore(Name: String): Boolean;
var
  F: File;
begin
  Assign(F, SEM_PATH + Name + '.SEM');
  {$I-}
  Rewrite(F, 1);
  {$I+}
  Result := IOResult = 0;
  if Result then
    Close(F);
end;

function WaitSemaphore(Name: String; Timeout: Integer): Boolean;
var
  StartTime: LongInt;
begin
  StartTime := GetTickCount;
  repeat
    if not FileExists(SEM_PATH + Name + '.SEM') then
    begin
      Result := CreateSemaphore(Name);
      Exit;
    end;
    Sleep(100);  // Wait 100ms
  until (GetTickCount - StartTime) > Timeout;

  Result := False;  // Timeout
end;

procedure ReleaseSemaphore(Name: String);
begin
  DeleteFile(SEM_PATH + Name + '.SEM');
end;
```

## Error Handling

### Comprehensive Error Management:

```pascal
type
  TErrorLevel = (elInfo, elWarning, elError, elFatal);

procedure LogError(Level: TErrorLevel; Msg: String;
                   ErrorCode: Integer);
var
  F: Text;
  Timestamp: String;
begin
  Timestamp := FormatDateTime('YYYY-MM-DD HH:NN:SS', Now);

  Assign(F, 'LOGS\ERROR.LOG');
  {$I-}
  Append(F);
  if IOResult <> 0 then
    Rewrite(F);
  {$I+}

  WriteLn(F, Timestamp, ' [', GetEnumName(TypeInfo(TErrorLevel),
          Ord(Level)), '] ', Msg, ' (Code: ', ErrorCode, ')');

  Close(F);

  // Fatal errors: shut down gracefully
  if Level = elFatal then
  begin
    Writeln('FATAL ERROR: ', Msg);
    Writeln('Check ERROR.LOG for details');
    Halt(ErrorCode);
  end;
end;
```

## Platform-Specific Implementation

### Conditional Compilation:

```pascal
{$IFDEF WIN32}
  uses Windows, WinSock;
{$ELSE}
  uses DOS, Crt;
{$ENDIF}

procedure InitializeCommunication;
begin
  {$IFDEF WIN32}
  // Win32 socket initialization
  var
    WSAData: TWSAData;
  begin
    if WSAStartup($0202, WSAData) <> 0 then
      raise Exception.Create('Cannot initialize WinSock');
  end;
  {$ELSE}
  // DOS serial port initialization
  InitFossil;
  {$ENDIF}
end;
```

## Debugging and Diagnostics

### Debug Logging System:

```pascal
{$IFDEF DEBUG}
var
  DebugLogFile: Text;
  DebugEnabled: Boolean = True;

procedure DebugLog(Msg: String);
begin
  if not DebugEnabled then Exit;

  Assign(DebugLogFile, 'DEBUG.LOG');
  {$I-}
  Append(DebugLogFile);
  if IOResult <> 0 then
    Rewrite(DebugLogFile);
  {$I+}

  WriteLn(DebugLogFile, FormatDateTime('HH:NN:SS.ZZZ', Now),
          ': ', Msg);
  Close(DebugLogFile);
end;

{$ELSE}
procedure DebugLog(Msg: String);
begin
  // No-op in release build
end;
{$ENDIF}
```

## Configuration Files

### System Configuration (CONFIG.DAT):

```pascal
type
  ConfigRecordType = packed record
    BBSName: String[50];
    SysOpName: String[35];
    Location: String[50];
    Phone: String[20];

    ComPort: Byte;              // 0-8 (0=local only)
    BaudRate: LongInt;
    InitString: String[80];

    TelnetPort: Word;
    MaxNodes: Byte;

    NewUserSecLevel: Byte;
    NewUserTime: Integer;

    // ... hundreds of other settings
  end;
```

## References

### Technical Standards

- **FidoNet**: FTS-0001 (Basic Packet Format)
- **FidoNet**: FSC-0048 (Type 2+ Packets)
- **ANSI**: ANSI X3.64 (Terminal Control)
- **Telnet**: RFC 854 (Telnet Protocol)
- **ZMODEM**: Professional-YAM documentation

### Pascal Language

- Borland Pascal 7.0 Language Guide
- Virtual Pascal Language Reference
- Free Pascal Documentation

### Win32 API

- Microsoft Win32 API Reference
- Windows SDK Documentation

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
