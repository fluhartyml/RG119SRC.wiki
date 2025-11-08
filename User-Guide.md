# User Guide

This comprehensive guide covers the day-to-day operation of your Renegade BBS v1.19 system, from startup to shutdown and everything in between.

## Starting Your BBS

### Normal Startup

1. **Launch the BBS**
   ```cmd
   cd C:\RG119
   RG.EXE
   ```

2. **WFC Screen Appears**
   - The Waiting for Call (WFC) screen displays system status
   - Shows last caller information
   - Displays system statistics
   - Ready to accept connections

3. **Monitor Activity**
   - Watch for incoming connections
   - Monitor system events
   - Check node status (multi-node systems)

### Command-Line Parameters

```cmd
RG.EXE [node] [options]

Examples:
  RG.EXE          - Start node 1
  RG.EXE 2        - Start node 2
  RG.EXE -LOCAL   - Start in local mode
  RG.EXE -BAUD:2400 - Set maximum baud rate
```

**Common Parameters:**
- `/NODE:n` - Specify node number
- `/LOCAL` - Local operation only
- `/BAUD:rate` - Set maximum baud rate
- `/PORT:n` - Specify COM port
- `/NOINIT` - Skip modem initialization

## WFC (Waiting for Call) Screen

### Screen Layout

```
+------------------------------------------------------------------+
| Renegade v1.19 Win32                    Node: 1   SysOp: Present|
+------------------------------------------------------------------+
| Last Caller: John Doe                           Time: 45 minutes |
| From: New York, NY                              Date: 11/07/2025 |
| Security: 50                                    Calls: 125       |
+------------------------------------------------------------------+
| Total Calls: 1,234          Active Users: 456      Files: 5,432 |
| Messages: 12,345            Uploads Today: 23      DLs: 89      |
+------------------------------------------------------------------+
| Status: Waiting for Call...                                      |
+------------------------------------------------------------------+
```

### Status Information

**System Statistics:**
- Total number of calls
- Active user count
- Total messages posted
- Total files available
- Daily upload/download counts

**Last Caller Information:**
- Username and location
- Security level
- Time spent online
- Number of calls
- Last call date/time

## SysOp Hotkeys (WFC Screen)

### Essential Commands

| Key | Function | Description |
|-----|----------|-------------|
| **Alt-L** | Local Login | Log in locally for testing/admin |
| **Alt-X** | Exit to DOS | Shut down the BBS |
| **Alt-H** | Hangup | Disconnect current caller |
| **Alt-C** | Chat Mode | Enter chat with current user |
| **Alt-M** | Main Menu | Force caller to main menu |
| **Alt-E** | Editor | Enter full-screen editor |
| **Alt-J** | Jump to DOS | Shell to DOS (BBS continues) |
| **Alt-T** | Terminate | End caller's session immediately |
| **Alt-Q** | Quiet Mode | Toggle page alert sounds |
| **Alt-A** | Activity Log | View current session log |
| **Alt-N** | Next Node | Switch to next node (multi-node) |
| **Alt-U** | User Edit | Edit current user's account |

### Advanced Commands

| Key | Function | Description |
|-----|----------|-------------|
| **Alt-F1** | Decrease Time | Reduce user's time remaining |
| **Alt-F2** | Increase Time | Add to user's time remaining |
| **Alt-F3** | Lock Keyboard | Lock user's input |
| **Alt-F4** | Unlock Keyboard | Unlock user's input |
| **Alt-F5** | Fast Logoff | Quick logoff without screens |
| **Alt-F10** | Screen Capture | Toggle session recording |

## User Management

### Creating User Accounts

**New User Registration:**
1. User connects and selects "New User"
2. System displays registration questionnaire
3. User provides required information:
   - Real name and handle
   - Location (city, state)
   - Phone number
   - Password
   - Optional demographics

4. SysOp validates new user:
   - Press **Alt-U** during session
   - Review user information
   - Upgrade security level if appropriate
   - Set access flags and restrictions

### Editing User Accounts

**Access User Editor:**
- During session: **Alt-U**
- From menu: SysOp menu → User Editor
- From WFC: Local login → User Editor

**Editable Fields:**
- Real name and handle
- Password (SysOp can reset)
- Security level (0-255)
- Access flags and restrictions
- Time per day/call limits
- Upload/download ratios
- Expiration date
- User notes and comments

### Security Levels

**Standard Level Structure:**

| Level | Description | Typical Access |
|-------|-------------|----------------|
| 0-9 | Unvalidated | Limited message reading only |
| 10-30 | Basic User | Messages, limited files |
| 40-60 | Validated | Full message/file access |
| 70-90 | Privileged | Extended time, special areas |
| 100-199 | Co-SysOp | User management, some admin |
| 200-254 | SysOp | Full access except config |
| 255 | Main SysOp | Complete system access |

### User Maintenance

**Regular Tasks:**
- Delete inactive users
- Validate pending accounts
- Reset user statistics
- Clear user warnings
- Update security levels

**Purge Inactive Users:**
```
Main Menu → SysOp Functions → User Utilities → Purge Users
Set criteria: Days inactive, security level, etc.
Review list before confirming deletion
```

## Message System Administration

### Managing Message Areas

**Create New Message Area:**
1. SysOp Menu → Message Area Editor
2. Add New Area
3. Configure:
   - Area name and description
   - Message type (local/echo/netmail)
   - Security requirements
   - Anonymous posting settings
   - Auto-signature usage
   - Moderator assignment

**Message Area Settings:**
- Maximum messages
- Days to keep messages
- Allow anonymous posting
- Require validation
- Network settings (if echo)
- Access security level

### Message Maintenance

**Pack Message Bases:**
- Removes deleted messages
- Reclaims disk space
- Rebuilds message indices
- Run during slow periods or events

**Monitor Message Activity:**
- Check for problem users
- Review flagged messages
- Monitor echo traffic
- Verify tosser operation

### Network Mail (FidoNet)

**Echo Management:**
1. Configure echo areas in message editor
2. Link to tosser configuration
3. Set up routing (if hub)
4. Monitor message flow

**Processing Mail:**
- Inbound: Tosser processes packets → BBS message bases
- Outbound: BBS messages → Scanner creates packets → Mailer sends

## File Area Administration

### Managing File Areas

**Create File Area:**
1. SysOp Menu → File Area Editor
2. Add New Area
3. Configure:
   - Area name and description
   - Physical directory path
   - Security requirements
   - Upload/download ratios
   - Free area (no ratio)
   - CD-ROM or online status

**File Area Organization:**
```
Recommended structure:
FILES\
  ├── GENERAL\    - General files
  ├── GAMES\      - Game files
  ├── UTILS\      - Utility programs
  ├── GRAPHICS\   - ANSI/graphics
  ├── DOCS\       - Documentation
  └── UPLOADS\    - User uploads (temp)
```

### File Maintenance

**Add Files to Area:**
1. Copy files to area directory
2. Run File List Generator
   - Automatically extracts FILE_ID.DIZ
   - Creates descriptions
   - Updates file database

**Manual File Entry:**
1. SysOp Menu → File Manager
2. Select area
3. Add file manually
4. Enter description
5. Set upload date and credits

**Regular Maintenance:**
- Scan for duplicate files
- Verify file integrity
- Update descriptions
- Remove outdated files
- Process upload validation queue

### Upload Validation

**Review Uploaded Files:**
1. SysOp Menu → Upload Validation
2. Review pending uploads:
   - Scan for viruses
   - Test file integrity
   - Verify description
   - Check for duplicates

3. Approve or reject:
   - Approve: Move to area, credit uploader
   - Reject: Delete file, notify uploader

## Door Games Management

### Installing Door Games

**Standard Installation:**
1. Create door directory:
   ```
   C:\RG119\DOORS\LORDGAME\
   ```

2. Install door game files

3. Add to Renegade:
   - SysOp Menu → Door Editor
   - Add New Door
   - Configure execution:
     ```
     Command: C:\RG119\DOORS\LORDGAME\START.BAT
     Drop File: DOOR.SYS
     Directory: C:\RG119\DOORS\LORDGAME\
     ```

4. Set security requirements

5. Test door execution

### Multi-Node Door Configuration

**Setup for Concurrent Access:**
1. Check if door supports multi-node
2. Configure separate data directories per node
3. Set up file locking (if supported)
4. Test multi-user access

**Door Drop Files:**
- DOOR.SYS - Most common, Renegade native
- DORINFO.DEF - Alternative format
- CHAIN.TXT - WWIV format
- Custom formats - Game specific

## Event Scheduling

### Configure System Events

**Event Types:**
- Network mail events (toss/scan)
- Maintenance operations
- Backup procedures
- External program execution
- Forced disconnections

**Create New Event:**
1. SysOp Menu → Event Editor
2. Add Event
3. Configure:
   - Event time (24-hour format)
   - Days of week (or all)
   - Error level (for batch files)
   - External command
   - Force users offline option
   - Duration estimate

**Example Events:**
```
Event 1: 02:00 Daily - Network Mail
  Command: C:\MAIL\TOSS.BAT
  Force Off: Yes
  Error Level: 1

Event 2: 03:00 Daily - Message Pack
  Command: C:\RG119\PACK.BAT
  Force Off: No
  Error Level: 2

Event 3: 04:00 Daily - Backup
  Command: C:\BACKUP\BACKUP.BAT
  Force Off: No
  Error Level: 3
```

### Event Best Practices

- Schedule during low-activity hours
- Allow sufficient time between events
- Test batch files before scheduling
- Monitor event logs for errors
- Avoid overlapping network events

## SysOp Chat

### Initiating Chat

**User Requests Chat:**
1. User pages SysOp from menu
2. Page alert sounds/displays
3. Press **Alt-C** to accept

**SysOp Initiates:**
1. Press **Alt-C** during user session
2. Chat begins immediately

### Chat Features

**Split-Screen Chat:**
```
+----------------------------------+
| SysOp: How can I help you?      |
|                                  |
+----------------------------------+
| User: I need help with uploads  |
|                                  |
+----------------------------------+
```

**Chat Commands:**
- **F1** - Help screen
- **F10** - End chat
- **ESC** - Minimize chat window
- Type normally to communicate

**Chat Options:**
- Save chat to log
- Toggle availability
- Set custom away message
- Configure alert sound

## System Monitoring

### Activity Logs

**View Current Session:**
- Press **Alt-A** at WFC
- Shows real-time activity
- Displays commands executed
- Tracks time usage

**Daily Logs:**
- Located in LOGS\ directory
- Named by date: CALLyymmdd.LOG
- Review for problems/security issues
- Archive older logs periodically

### Statistics Monitoring

**System Statistics:**
- Total calls and users
- Peak usage times
- Popular message areas
- Most downloaded files
- Door game usage

**User Statistics:**
- Top callers
- Top uploaders/downloaders
- Most active message posters
- Time usage patterns

### Security Monitoring

**Watch For:**
- Failed login attempts
- Hacking attempts
- Inappropriate content
- Ratio violations
- Duplicate accounts
- Suspicious activity patterns

**Security Measures:**
- Review security logs
- Lock problem accounts
- Adjust security levels
- Set access restrictions
- Ban users if necessary

## Customization

### ANSI Screens

**Screen Files:**
- Located in ANSI\ directory
- .ANS extension
- Display for specific events:
  - Welcome screen
  - Goodbye screen
  - Menu screens
  - Bulletin screens
  - File area lists

**Creating Custom Screens:**
1. Use ANSI editor (TheDraw, ACiDDraw, PabloDraw)
2. Save as .ANS file
3. Place in ANSI\ directory
4. Configure display file in menu editor

### Menu Customization

**Edit Menus:**
1. SysOp Menu → Menu Editor
2. Select menu to edit
3. Modify:
   - Menu display file
   - Hot-key commands
   - Command security
   - Menu text strings
   - Help screens

**Menu Commands:**
- System commands (messages, files, etc.)
- External door programs
- Custom batch files
- Nested menus
- Display files

### Color Configuration

**ANSI Color Codes:**
- Customize color scheme
- Set default colors
- User-selectable colors
- Context-based colors

### Language Files

**Multi-Language Support:**
1. Edit language files (.TXT)
2. Translate system prompts
3. Create language selection menu
4. Allow user language choice

## Backup and Maintenance

### Regular Backups

**Critical Files to Backup:**
```
DATA\          - All configuration files
MSGS\          - Message bases
USER.LST       - User database
*.DAT          - System data files
MENUS\         - Custom menus
ANSI\          - Custom screens
```

**Backup Schedule:**
- Daily: User data, messages
- Weekly: Full system backup
- Monthly: Archive backup offsite

### Routine Maintenance

**Daily Tasks:**
- Review caller logs
- Validate new users
- Check upload queue
- Monitor system resources
- Respond to user feedback

**Weekly Tasks:**
- Pack message bases
- Purge old messages
- Clean temporary files
- Verify file areas
- Update door games

**Monthly Tasks:**
- Purge inactive users
- Archive old logs
- Update statistics
- Review security settings
- Full system backup

### Database Maintenance

**Rebuild Indices:**
- Run pack utilities
- Rebuild user index
- Rebuild file indices
- Verify data integrity

**Repair Utilities:**
- Fix corrupted databases
- Recover messages
- Restore user data
- Emergency recovery tools

## Shutdown Procedures

### Normal Shutdown

1. Wait for all users to logoff
   - Or notify users and force logoff

2. Press **Alt-X** at WFC

3. Confirm shutdown

4. Wait for graceful exit

### Emergency Shutdown

**Force Immediate Shutdown:**
- Ctrl-Break (if hung)
- Kill process (Task Manager)
- Note: May cause data corruption

**Recovery After Crash:**
1. Check system integrity
2. Run repair utilities
3. Review error logs
4. Restore from backup if needed

## Troubleshooting Common Issues

### User Can't Login

**Check:**
- Account status (locked/deleted)
- Password correct
- Time restrictions
- Expiration date
- System capacity

### Message/File Areas Not Appearing

**Verify:**
- User security level adequate
- Area not marked hidden
- Database not corrupted
- Proper configuration

### Door Won't Execute

**Troubleshoot:**
- Check door path
- Verify drop file format
- Test door manually
- Review door configuration
- Check file permissions

### Network Mail Not Processing

**Review:**
- Tosser configuration
- Mailer operation
- File permissions
- Disk space
- Network connectivity

## Advanced Operations

### Multi-Node Management

**Monitor Multiple Nodes:**
- Use **Alt-N** to cycle through nodes
- Check node activity
- Manage individual users
- Balance system load

### Database Tools

**Direct Database Access:**
- Use with caution
- Backup before editing
- Third-party utilities available
- Emergency recovery only

### Performance Tuning

**Optimization:**
- Adjust cache sizes
- Configure memory usage
- Optimize file placement
- Monitor resource usage
- Tune network settings

## Best Practices

### SysOp Guidelines

1. **Be Present**: Monitor your BBS regularly
2. **Be Responsive**: Answer user questions promptly
3. **Be Fair**: Apply rules consistently
4. **Be Proactive**: Prevent problems before they occur
5. **Be Organized**: Maintain good file/message organization

### Community Building

- Welcome new users personally
- Encourage message participation
- Host online events
- Recognize active users
- Create engaging content

### Legal and Ethical

- Post acceptable use policy
- Moderate content appropriately
- Respect copyright laws
- Protect user privacy
- Maintain appropriate content standards

## Resources and Support

### Documentation

- COMPILE.TXT - Build instructions
- README.md - Project overview
- Wiki - Comprehensive documentation
- Source code comments

### Community

- GitHub Issues - Bug reports and features
- Email support - michael@fluharty.com
- BBS communities - Connect with other sysops

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
