# Troubleshooting

This guide helps you diagnose and resolve common issues with RG119SRC. Problems are organized by category with detailed solutions.

## Build and Compilation Issues

### Error: Cannot Find Unit Files

**Symptoms:**
```
Error: Unit COMMON not found
Fatal: Cannot compile unit
```

**Causes:**
- Unit search path not configured
- Missing source files
- Incorrect compiler settings

**Solutions:**

1. **Check Compiler Configuration**
   ```cmd
   # Verify unit path in BPC.CFG or VPC.CFG
   -Up.\SOURCE;.\UNITS
   ```

2. **Verify Source Files**
   ```cmd
   DIR SOURCE\*.PAS
   # Ensure all required units present
   ```

3. **Set Environment Variables**
   ```cmd
   SET PATH=C:\VP\BIN;%PATH%
   SET VPC_ROOT=C:\VP
   ```

4. **Compile Units First**
   ```cmd
   # Compile dependencies before main program
   vpc COMMON.PAS
   vpc MAIL0.PAS
   vpc RG.PAS
   ```

### Error: Type Mismatch (INTEGER vs SMALLINT)

**Symptoms:**
```
Error: Incompatible types: got "Integer" expected "SmallInt"
```

**Cause:**
- DOS to Win32 porting issue
- INTEGER changed from 16-bit to 32-bit

**Solution:**

```pascal
// Update variable declarations
// Old:
var
  Count: Integer;

// New (if 16-bit needed):
var
  Count: SmallInt;

// Or (if 32-bit acceptable):
var
  Count: LongInt;
```

### Error: WORD Type Not Found

**Symptoms:**
```
Error: Unknown identifier "WORD"
```

**Cause:**
- Win32 port requires SMALLWORD instead

**Solution:**

```pascal
// Replace WORD with SMALLWORD
// Old:
var
  Value: WORD;

// New:
var
  Value: SMALLWORD;
```

### Error: ASM Block Won't Compile

**Symptoms:**
```
Error: Assembler syntax error
Error: Invalid instruction
```

**Cause:**
- DOS ASM code incompatible with Win32

**Solution:**

Replace with Win32 API or Pascal equivalent:

```pascal
// DOS ASM (won't work in Win32):
asm
  mov ah, 09h
  int 21h
end;

// Win32 replacement:
{$IFDEF WIN32}
  Windows.WriteConsole(StdOut, @Buffer, Length, BytesWritten, nil);
{$ELSE}
  asm
    mov ah, 09h
    int 21h
  end;
{$ENDIF}
```

### Error: Stack Overflow

**Symptoms:**
```
Runtime error 202: Stack overflow
```

**Causes:**
- Excessive recursion
- Large local variables
- Insufficient stack allocation

**Solutions:**

1. **Increase Stack Size**
   ```pascal
   {$M 16384,0,655360}  // Stack, MinHeap, MaxHeap
   ```

2. **Move Large Variables to Heap**
   ```pascal
   // Bad:
   var
     BigArray: Array[1..10000] of Integer;

   // Good:
   var
     BigArray: ^Array[1..10000] of Integer;
   begin
     New(BigArray);
     try
       // Use array
     finally
       Dispose(BigArray);
     end;
   end;
   ```

3. **Reduce Recursion Depth**
   ```pascal
   // Convert recursive to iterative
   ```

### Error: Out of Memory

**Symptoms:**
```
Runtime error 203: Heap overflow
```

**Solutions:**

1. **Increase Heap Size**
   ```pascal
   {$M 65520,0,655360}
   ```

2. **Check for Memory Leaks**
   ```pascal
   // Always dispose allocated memory
   New(P);
   try
     // Use pointer
   finally
     Dispose(P);  // Don't forget!
   end;
   ```

3. **Free Unused Resources**
   ```pascal
   // Close files when done
   // Dispose unused objects
   // Clear large data structures
   ```

## Runtime Issues

### BBS Won't Start

**Symptoms:**
- Program exits immediately
- "File not found" errors
- Configuration errors

**Diagnostic Steps:**

1. **Check Data Files**
   ```cmd
   DIR DATA\*.DAT
   # Verify STATUS.DAT, USER.LST, etc. exist
   ```

2. **Verify Directory Structure**
   ```
   C:\RG119\
     ├── DATA\
     ├── MSGS\
     ├── FILES\
     ├── LOGS\
     └── TEMP\
   ```

3. **Run in Debug Mode**
   ```cmd
   RG.EXE -DEBUG
   ```

4. **Check Logs**
   ```cmd
   TYPE LOGS\ERROR.LOG
   ```

**Common Fixes:**

- **Missing Files**: Run initialization utility
- **Corrupt Files**: Restore from backup
- **Wrong Path**: Update configuration
- **Permissions**: Run as administrator

### Cannot Create User Accounts

**Symptoms:**
- "Error creating user" message
- Users not saved
- Login fails after registration

**Checks:**

1. **User Database**
   ```cmd
   # Verify USER.LST exists and isn't read-only
   ATTRIB USER.LST
   ```

2. **Disk Space**
   ```cmd
   # Ensure adequate free space
   DIR C:
   ```

3. **File Permissions**
   ```cmd
   # Verify write access
   ICACLS DATA\USER.LST
   ```

**Solutions:**

1. **Rebuild User Database**
   ```cmd
   # Backup first
   COPY USER.LST USER.BAK
   # Run rebuild utility
   RGUTIL.EXE /REBUILD
   ```

2. **Check User Limit**
   ```pascal
   // Verify MaxUsers not reached
   if UserCount < MaxUsers then
   ```

3. **Verify Permissions**
   - Run as administrator
   - Check antivirus exclusions
   - Verify disk not full

### Messages Won't Display

**Symptoms:**
- Blank message areas
- "No messages" when messages exist
- Message count incorrect

**Diagnostic:**

1. **Check Message Files**
   ```cmd
   DIR MSGS\*.MSG
   DIR MSGS\*.IDX
   ```

2. **Verify Indices**
   ```cmd
   # Index files should match message files
   ```

3. **Check User Security**
   - Verify user security level adequate
   - Check area access permissions

**Solutions:**

1. **Reindex Messages**
   ```
   SysOp Menu → Message Utilities → Reindex
   ```

2. **Pack Message Base**
   ```
   SysOp Menu → Message Utilities → Pack Messages
   ```

3. **Rebuild Message Indices**
   ```cmd
   RGUTIL.EXE /REINDEX
   ```

### File Areas Empty

**Symptoms:**
- No files displayed
- File count shows 0
- Cannot upload files

**Checks:**

1. **File Area Configuration**
   - Verify directory paths
   - Check security settings
   - Confirm area enabled

2. **Physical Files**
   ```cmd
   DIR FILES\GENERAL\*.*
   ```

3. **File Database**
   ```cmd
   DIR DATA\FILES.DAT
   ```

**Solutions:**

1. **Regenerate File Lists**
   ```
   SysOp Menu → File Utilities → Generate Lists
   ```

2. **Add Files Manually**
   ```
   SysOp Menu → File Manager → Add Files
   ```

3. **Check Directory Path**
   - Verify path in configuration
   - Use absolute paths
   - Check for typos

### Doors Won't Execute

**Symptoms:**
- Door exits immediately
- "Cannot execute" error
- Door hangs BBS

**Common Issues:**

1. **Path Problems**
   ```
   # Verify door path in configuration
   Door Path: C:\RG119\DOORS\LORDGAME\
   Executable: START.BAT
   ```

2. **Drop File Issues**
   ```
   # Check drop file format
   Drop File: DOOR.SYS
   # Verify file created
   DIR DOOR.SYS
   ```

3. **Permission Issues**
   - Door directory not writable
   - Executable not set
   - Antivirus blocking

**Solutions:**

1. **Test Door Manually**
   ```cmd
   CD C:\RG119\DOORS\LORDGAME
   START.BAT
   ```

2. **Verify Drop File**
   ```cmd
   TYPE DOOR.SYS
   # Should show proper format
   ```

3. **Check Door Configuration**
   - Correct command line
   - Proper directory
   - Right drop file format
   - Security level set

4. **Multi-Node Conflicts**
   - Verify door supports multi-node
   - Check file locking
   - Use separate data directories

## Network and Communication Issues

### Modem Won't Initialize

**Symptoms:**
- "Cannot open COM port" error
- Modem doesn't respond
- Cannot detect modem

**Checks:**

1. **COM Port Settings**
   ```
   Config → Communication → COM Port: COM1
   Baud Rate: 38400
   ```

2. **Physical Connection**
   - Modem powered on
   - Cable connected
   - Correct COM port

3. **Port Conflicts**
   ```cmd
   # Check if port in use
   MODE COM1
   ```

**Solutions:**

1. **Update Init String**
   ```
   # Standard Hayes compatible:
   AT&F E1 V1 X4 &C1 &D2 S0=1
   ```

2. **Change COM Port**
   - Try different port
   - Update configuration
   - Check Windows Device Manager

3. **Test Modem**
   ```cmd
   # Use terminal program
   ECHO AT > COM1
   # Should respond: OK
   ```

### Telnet Connections Fail

**Symptoms:**
- Cannot connect via telnet
- Connection refused
- Connection drops immediately

**Diagnostic:**

1. **Check BBS Running**
   ```cmd
   # Verify process active
   TASKLIST | FIND "RG.EXE"
   ```

2. **Test Locally**
   ```cmd
   telnet localhost 2323
   ```

3. **Check Port**
   ```cmd
   netstat -an | find "2323"
   # Should show LISTENING
   ```

**Solutions:**

1. **Firewall Configuration**
   ```cmd
   # Add firewall rule
   netsh advfirewall firewall add rule name="Renegade BBS" dir=in action=allow protocol=TCP localport=2323
   ```

2. **Router Port Forwarding**
   - Forward port 2323 to BBS machine
   - Check router firewall
   - Verify external IP

3. **Binding Issues**
   - Check IP binding in config
   - Try 0.0.0.0 (all interfaces)
   - Verify no port conflicts

### FidoNet Mail Not Processing

**Symptoms:**
- No echomail appearing
- Outbound mail not sent
- Tosser errors

**Checks:**

1. **Mailer Operation**
   ```cmd
   # Check mailer running
   # Review mailer logs
   ```

2. **Tosser Configuration**
   - Verify paths correct
   - Check area definitions
   - Review tosser logs

3. **File Permissions**
   ```cmd
   # Verify access to mail directories
   DIR \MAIL\INBOUND
   DIR \MAIL\OUTBOUND
   ```

**Solutions:**

1. **Manual Mail Toss**
   ```cmd
   CD \MAIL
   TOSS.EXE
   ```

2. **Check Address Configuration**
   - Verify FidoNet address
   - Check routing
   - Confirm uplink configuration

3. **Review Error Logs**
   ```cmd
   TYPE \MAIL\TOSS.LOG
   # Look for path or permission errors
   ```

## Performance Issues

### BBS Running Slowly

**Symptoms:**
- Slow screen updates
- Delayed responses
- Laggy file transfers

**Diagnostic:**

1. **Check System Resources**
   ```cmd
   # CPU usage
   TASKLIST /V
   # Memory usage
   # Disk activity
   ```

2. **Review Configuration**
   - Excessive logging enabled
   - Too many simultaneous nodes
   - Large message bases

**Solutions:**

1. **Pack Message Bases**
   ```
   # Removes deleted messages
   # Rebuilds indices
   # Reclaims space
   ```

2. **Optimize File Areas**
   - Remove duplicate files
   - Update file indices
   - Archive old files

3. **Tune Configuration**
   - Reduce logging verbosity
   - Adjust cache sizes
   - Limit concurrent users

4. **Hardware Upgrades**
   - Add RAM
   - Faster disk (SSD)
   - Better CPU

### High Memory Usage

**Symptoms:**
- Memory usage grows over time
- System becomes unstable
- "Out of memory" errors

**Causes:**
- Memory leaks
- Large cache settings
- Too many nodes

**Solutions:**

1. **Restart Regularly**
   ```cmd
   # Schedule nightly restart
   ```

2. **Monitor Memory**
   ```cmd
   # Track memory usage over time
   TASKLIST /FI "IMAGENAME eq RG.EXE"
   ```

3. **Adjust Cache**
   - Reduce buffer sizes
   - Limit cached data
   - Optimize memory settings

## Data Corruption Issues

### Corrupted User Database

**Symptoms:**
- Cannot login
- User data incorrect
- "Database error" messages

**Recovery:**

1. **Restore from Backup**
   ```cmd
   COPY USER.BAK USER.LST
   ```

2. **Rebuild User Index**
   ```cmd
   RGUTIL.EXE /REBUILD_USERS
   ```

3. **Manual Recovery**
   - Export user data if possible
   - Recreate database
   - Import users

### Corrupted Message Base

**Symptoms:**
- Missing messages
- Cannot post messages
- Message numbers wrong

**Recovery:**

1. **Backup First**
   ```cmd
   XCOPY MSGS MSGS.BAK /S
   ```

2. **Pack and Rebuild**
   ```
   SysOp Menu → Message Utilities → Pack
   SysOp Menu → Message Utilities → Reindex
   ```

3. **Emergency Recovery**
   ```cmd
   # Use message recovery utility
   RGUTIL.EXE /RECOVER_MSGS
   ```

### Corrupted Configuration

**Symptoms:**
- BBS won't start
- Settings lost
- Strange behavior

**Recovery:**

1. **Restore Config**
   ```cmd
   COPY DATA\*.BAK DATA\*.DAT
   ```

2. **Reconfigure**
   - Run config utility
   - Re-enter settings
   - Test thoroughly

## Windows-Specific Issues

### Win32 Compatibility Issues

**Symptoms:**
- Runs on older Windows, not newer
- Vista/7/8/10 problems
- 64-bit Windows issues

**Solutions:**

1. **Compatibility Mode**
   ```
   Right-click RG.EXE
   Properties → Compatibility
   Select: Windows XP SP3
   Check: Run as administrator
   ```

2. **32-bit Subsystem**
   ```cmd
   # Verify 32-bit support enabled
   # Required on 64-bit Windows
   ```

3. **Virtual Machine**
   - Use VM for older Windows
   - Better compatibility
   - Isolated environment

### Antivirus Blocking

**Symptoms:**
- Files deleted
- Cannot write files
- Execution blocked

**Solutions:**

1. **Add Exclusions**
   ```
   Antivirus → Settings → Exclusions
   Add: C:\RG119\
   Add: RG.EXE
   ```

2. **Whitelist BBS**
   - Add process to whitelist
   - Exclude data directories
   - Allow network activity

### File Permission Errors

**Symptoms:**
- "Access denied" errors
- Cannot create files
- Cannot update database

**Solutions:**

1. **Run as Administrator**
   ```
   Right-click RG.EXE
   Run as administrator
   ```

2. **Adjust Permissions**
   ```cmd
   # Grant full control
   ICACLS C:\RG119 /grant Users:F /T
   ```

3. **Move to User Directory**
   - Install outside Program Files
   - Use C:\RG119 instead
   - Avoid UAC issues

## Emergency Procedures

### Complete System Recovery

**If BBS won't start and all else fails:**

1. **Backup Current State**
   ```cmd
   XCOPY C:\RG119 C:\RG119.BAK /S /E /I
   ```

2. **Fresh Installation**
   - Install clean copy
   - Don't overwrite data

3. **Restore Data Files**
   ```cmd
   COPY C:\RG119.BAK\DATA\*.* C:\RG119\DATA\
   COPY C:\RG119.BAK\MSGS\*.* C:\RG119\MSGS\
   ```

4. **Rebuild Indices**
   ```cmd
   RGUTIL.EXE /REBUILD_ALL
   ```

5. **Test Thoroughly**
   - Test login
   - Check messages
   - Verify files
   - Test doors

### Data Loss Prevention

**Best Practices:**

1. **Regular Backups**
   ```batch
   @ECHO OFF
   REM Daily backup script
   SET BACKUP=D:\BACKUPS\RG119_%DATE%
   XCOPY C:\RG119\DATA %BACKUP%\DATA\ /S /E /I
   XCOPY C:\RG119\MSGS %BACKUP%\MSGS\ /S /E /I
   ```

2. **Version Control**
   - Keep backup generations
   - Weekly full backups
   - Daily incremental backups

3. **Offsite Backup**
   - Cloud storage
   - External drive
   - Remote server

## Getting Help

### Before Asking for Help

**Gather Information:**

1. **System Details**
   - Windows version
   - RG119SRC version
   - Compiler used (BP/VP/FPC)

2. **Error Messages**
   - Exact error text
   - When error occurs
   - What triggers it

3. **Recent Changes**
   - Configuration changes
   - New software installed
   - System updates

4. **Logs**
   ```cmd
   # Collect relevant logs
   TYPE LOGS\ERROR.LOG
   TYPE LOGS\SYSTEM.LOG
   ```

### Support Channels

1. **GitHub Issues**
   - Bug reports
   - Feature requests
   - https://github.com/fluhartyml/RG119SRC/issues

2. **Email Support**
   - michael@fluharty.com
   - Include system details
   - Attach relevant logs

3. **Community Forums**
   - BBS communities
   - Pascal programming forums
   - Vintage computing groups

### Bug Report Template

```markdown
## Environment
- OS: Windows 10 64-bit
- RG119SRC Version: 1.19
- Compiler: Virtual Pascal 2.1

## Problem Description
Brief description of the issue

## Steps to Reproduce
1. Step one
2. Step two
3. Step three

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Error Messages
```
Paste error messages here
```

## Logs
```
Paste relevant log entries
```

## Additional Context
Any other relevant information
```

## Diagnostic Utilities

### Built-in Utilities

**RGUTIL.EXE:**
```cmd
RGUTIL.EXE /REBUILD       - Rebuild databases
RGUTIL.EXE /REINDEX       - Reindex messages
RGUTIL.EXE /PACK          - Pack message bases
RGUTIL.EXE /CHECK         - Check integrity
RGUTIL.EXE /RECOVER       - Recover data
```

### External Tools

**Useful Utilities:**
- Hex editor - Data file inspection
- File monitor - Track file access
- Network monitor - Debug connections
- Process monitor - Track system calls

## Preventive Maintenance

### Daily Tasks
- Monitor system logs
- Check disk space
- Verify backups
- Review user activity

### Weekly Tasks
- Pack message bases
- Clean temporary files
- Review file uploads
- Update statistics

### Monthly Tasks
- Full system backup
- Purge old logs
- Archive old messages
- Update door games
- Review security

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
