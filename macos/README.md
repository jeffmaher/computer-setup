# macOS Setup

Last updated and tested on macOS 27 (Golden Gate).

## How this setup is organized

This Mac uses three accounts:

- **Admin** account, used only to install software and change machine-wide settings.
- **Work** account (standard user), for everything work-related.
- **Personal** account (standard user), for everything personal.

Keeping work and personal in separate standard accounts means code, browser sessions, and credentials in one can't be read from the other, and nothing you run day to day has admin rights.

The scripts are split the same way:

| Script | Run from | How often |
| --- | --- | --- |
| `setup-machine.zsh` | Admin account | Once per Mac |
| `setup-user.zsh` | Each account | Once per account |
| `setup-ssh-and-github.zsh` | Each account | Once per account |

# 0. Wipe the Mac (optional)

If the Mac is already set up and you want to start fresh, erase it first. This deletes everything on the Mac.

Before erasing:

- Back up any files you want to keep to an external drive or cloud storage
- Push any code repositories, so nothing exists only on this Mac
- Make a list of the apps you have installed (`ls /Applications`), to use when reinstalling
- Confirm your password manager has everything, including two-factor recovery codes
- If work manages device checks for this Mac, confirm with IT that re-enrolling the device is fine

To erase: System Settings > General > Transfer or Reset > Erase All Content and Settings. This also signs out of your Apple Account and turns off Find My.

During first time setup (step 1), don't transfer information from a backup or another Mac, so the old setup doesn't come back.

After setting up SSH keys (step 5), remove the old Mac's SSH keys from GitHub and anywhere else they were registered.

# 1. First time setup

Get through all the setup screens, entering essentials (user account, Wi-Fi) and skipping optional steps (Apple Account, Touch ID, Apple Intelligence, Siri) since they're configured later in this guide.

When asked about FileVault, choose to create a recovery key rather than letting your iCloud account unlock the disk, and save the key in your password manager.

The account you create during setup is an admin account. Use it as your **admin** account: give it a name like "Admin" and a strong password stored in your password manager.

# 2. Get the scripts

Download the scripts in each account where you run them, starting with the admin account. Don't share one copy between accounts: a shared, writable copy could be edited from one account and then run from the admin account.

1. In Safari, download https://github.com/jeffmaher/computer-setup/archive/refs/heads/main.zip
1. In Finder, open Downloads and double-click the ZIP to unzip it, if Safari hasn't already. This creates a `computer-setup-main` folder.
1. In Terminal, go to the scripts folder, and run the scripts from there:

	```
	cd ~/Downloads/computer-setup-main/macos
	```

# 3. Create the work and personal accounts

From the admin account, go to System Settings > Users & Groups > Add User, and create:

- A **Standard** account for work
- A **Standard** account for personal

Make sure each account can unlock FileVault at startup. Accounts created by an admin normally can, and you can confirm in Terminal with:

```
sysadminctl -secureTokenStatus <account-short-name>
```

It should report that the secure token is enabled.

# 4. Machine-level setup (admin account)

Run this once, from the admin account, in the scripts folder from step 2:

```
zsh setup-machine.zsh
```

The script shows what it will change, asks for confirmation, and reports any step that fails.

## Automatically configured

**ℹ️ These are configured by `setup-machine.zsh` and apply to every account.**

- Computer name (optional prompt; also sets the network host name)
- Startup sound: Off
- Firewall: On
- Wake for network access: Never
- Turn display off on battery when inactive: 3 minutes
- Turn display off on power adapter when inactive: 10 minutes
- Command Line Tools (compilers and git), if not already installed. The script opens Apple's installer and waits for you to finish it.

## Manually configured

**✋ These steps aren't automated, so you have to do them by hand, once from the admin account.**

### Software Update

System Settings > General > Software Update > Automatic Updates (info button):

- Keep "Install Security Responses and system files" On.
- Decide whether to install macOS updates automatically. If work checks the OS version for compliance, don't let updates lag for long.
- Beta Updates: Off

### Wi-Fi and Bluetooth

Add the Wi-Fi networks you use regularly and pair Bluetooth devices. These are generally shared across accounts, so doing it once is usually enough. If you have a hotspot (like with your phone), go to the settings for that connection and enable "Low Power Mode" so that it doesn't do big things like download updates while you're using it.

### Touch ID

Fingerprints belong to individual accounts, and the Mac can only store a limited number in total. Decide which fingers go to which account, then add them from within each account (step 5).

# 5. Per-account setup (work and personal accounts)

Log into each account and do everything in this section. Start by getting the scripts in that account (step 2). Optionally run `setup-user.zsh` in the admin account too, so it's comfortable to use.

## Settings

Close System Settings first, then:

```
zsh setup-user.zsh
```

The script shows everything it plans to change, asks for confirmation, and displays each change as it's applied. It doesn't need admin rights.

If a setting can't be applied, the script says so and lists it at the end with where to set it by hand.

### Automatically configured

**ℹ️ These are configured by `setup-user.zsh`. You don't need to change them manually, but they're listed here so you know what was set.**

#### General

- Airdrop & Handoff
	- Allow Handoff between this Mac and your iCloud devices: Off
	- Airplay Receiver: Off
- Date & Time
	- 24-hour time: On
- Language & Region
	- First day of week: Monday

#### Accessibility

- Display
	- Differentiate without color: On
	- Reduce transparency: On

#### Appearance

- Show scroll bars: Always

#### Desktop & Dock

- Minimize windows into application icon: On
- Automatically hide and show the Dock: On
- Show suggested and recent apps in Dock: Off
- Show Widgets: (unselect both "On Desktop" and "In Stage Manager")
- Prefer tabs when opening documents: Always
- Group windows by application: On
- Displays have separate Spaces: Off (each Space covers every display, so switching Spaces switches all displays together; log out and back in to apply)
- Hot Corners > Bottom Right: Off (disables Quick Note)

#### Screensaver

- Start screen saver: Never

#### Screenshots

- Save location: ~/Pictures/Screenshots

#### Sound

- Play user interface sound effects: Off
- Play feedback when volume is changed: On

#### Lock Screen

- Require password after screen saver begins or display is turned off: Immediately (the script asks for your account password to set this)

#### Finder

- General
	- Show these items on the desktop: (All off)
- Advanced
	- Show all filename extensions: On
	- Show warning before removing from iCloud Drive: Off
	- Remove items from the Trash after 30 days: On
	- When performing a search: Search the current folder

#### Spotlight

- Show related content: Off

#### Mouse

- Natural scrolling: Off

#### Shell

- Tab completion initialization added to ~/.zshrc (enables completions for tools like uv, git, etc.)

### Manually configured

**✋ These steps aren't automated, so you have to do them by hand in each account.**

#### Apple Account

Sign in with the Apple Account that belongs to this context (for example, your personal Apple Account only in the personal account).

- Media & Purchases
	- Use Touch ID for Purchases: On

#### iCloud

In accounts signed into an Apple Account:

- Saved to iCloud > See all...: turn on the services you use and turn off the ones you don't
- Advanced Data Protection: On
	1. Set up a recovery contact or recovery key first (System Settings > your name > Sign-In & Security > Account Recovery). This is your Apple Account's recovery key, not the FileVault one. Save it in your password manager.
	1. Turn on Advanced Data Protection; it asks you to confirm the recovery method

#### Siri

Turning Siri on involves confirmation and setup prompts, so it's done by hand.

- System Settings > Siri
	- Turn on Siri, and choose Siri AI if offered (shown as "Try Siri AI (Beta)" in macOS 27)
	- Allow Siri when locked: Off
- Apple Intelligence: On (where available)

#### Accessibility

- Display
	- Show toolbar button shapes: On

#### Appearance

- Appearance: Auto

#### Displays

- True Tone: Off
- If you're using multiple displays, arrange these accordingly using "Arrange" and, if on a laptop, set "Use as" to "Main Display"
- Advanced
	- Turn off (if not using):
		- Allow your pointer and keyboard to move between any nearby Mac or iPad
		- Push through the edge of a display to connect a nearby Mac or iPad
- Night Shift
	- Schedule: Sunset to Sunrise

#### Sound

- Choose your external devices for Output and Input, both when plugged and unplugged from your dock/monitor
- Alert sound: Funky

#### Focus

- Do Not Disturb
	- Set a schedule:
		1. Add a schedule
		1. Time-based
		1. Start: 21:30
		1. End: 8:00
		1. Days: All
	- Allowed People: (If you have contacts synced, anyone you want to be able to get through)

#### Touch ID & Password

Add this account's fingerprints (see the plan from step 4).

#### Login Items & Extensions

Review System Settings > General > Login Items & Extensions and turn off anything you don't need.

#### Trackpad

- Tracking speed: 7

#### Mouse

- Tracking speed: 5
- Scrolling speed: 6

#### Finder

- Sidebar, turn off:
	- Shared
	- Applications
	- Desktop
	- iCloud Drive
	- AirDrop

#### Spotlight

- Help Apple Improve Searches: Off
- Results from Apps: turn Off all except:
	- Calculator
	- Contacts
	- Dictionary
	- Shortcuts
	- System Settings

#### Safari

In Safari > Settings:

- General
	- New windows open with: Empty Page
	- New tabs open with: Empty Page
	- Remove history items: After one month
	- Open "safe" files after downloading: Unchecked
- Tabs
	- Tab layout: Compact
	- Show color in tab bar: Unchecked
	- Organize Tabs: Show Related Tabs (suggests groupings instead of rearranging tabs automatically)
- Search
	- Search engine: DuckDuckGo
	- Include search engine suggestions: Unchecked
	- Include Safari Suggestions: Unchecked
	- Enable Quick Website Search: Unchecked
	- Preload Top Hit in the background: Unchecked
	- Show Start Page: Unchecked
- Security
	- Non-secure site connections
		- Warn before connecting to a website over HTTP: Checked
- Advanced
	- Show features for web developers: Checked

## SSH and GitHub

Run the SSH and Git script in each account that uses git:

```
zsh setup-ssh-and-github.zsh
```

The script first asks whether to set up separate personal and work GitHub accounts:

- **No:** sets up one git identity and one SSH key (`~/.ssh/id_ed25519`).
- **Yes:** sets up two identities, each with its own SSH key (`~/.ssh/id_ed25519_personal` and `~/.ssh/id_ed25519_work`):
	- Personal is the default everywhere.
	- Work is used for any repo inside the work projects folder (default `~/code/work`) or its sub-folders, through a conditional `includeIf` in your global git config. Clone with the normal GitHub address. No special host name is needed: `cd ~/code/work && git clone git@github.com:company/repo.git`, or from anywhere, `git clone git@github.com:company/repo.git ~/code/work/repo`.
	- **Keep all work repos inside the work folder or its sub-folders.** That's what makes git use your work key and email. A work repo cloned anywhere else uses your personal account instead: private repos fail to clone, and commits get your personal email.
	- A personal projects folder (default `~/code/personal`) is created to keep personal repos together. It's just for tidiness: the personal identity applies anywhere outside the work folder. It can't be inside the work folder.
	- You can type either folder as `~/...`, a full path, or a path relative to your home folder.
	- `ssh-add-personal` and `ssh-add-work` aliases are added to `~/.zshrc`, if you want to load keys by hand.

Keys stay in the SSH agent for 24 hours. Their passphrases are never saved to the Keychain.

It's safe to run again. Existing SSH keys are kept instead of being replaced. Entries are only added to `~/.ssh/config` if they're not already there, so your existing config stays as it is.

## Apps

Install the apps each account needs: web browsers, password manager, storage apps, and device controllers (like for keyboards, cameras, etc.).

Installing into `/Applications` asks for the admin account's name and password. To keep an app to just one account, install it into `~/Applications` instead.

## Window tiling

macOS's built-in tiling doesn't work well when Spaces span all displays, there's tiling jitter with many apps, and its shortcuts clash with other apps. Rectangle is more reliable for tiling, and HyperKey allows you to use the Caps Lock key as a modifier key so that non-conflicting, but ergonomic, keyboard shortcuts can be used for tiling.

1. **Install Hyperkey** from https://hyperkey.app. Open it, give it Accessibility access when asked, then in its settings:
	- Remap Caps Lock to the Hyper key
	- Launch on login: On
1. **Install Rectangle** from https://rectangleapp.com. Open it and give it Accessibility access when asked.
	- When Rectangle asks to turn off macOS's own tiling, let it. Otherwise the two fight over windows.
	- In Rectangle's settings, turn on Launch on login.
1. **Set Rectangle's shortcuts** in its settings. Press Caps Lock with the key to record each one.
	- Left Half: Hyper + Y
	- Right Half: Hyper + O
	- Top Half: Hyper + H
	- Bottom Half: Hyper + N
	- Top Left: Hyper + U
	- Top Right: Hyper + I
	- Bottom Left: Hyper + J
	- Bottom Right: Hyper + K
	- Maximize (fill the screen): Hyper + M
	- Win Arrow Keys modifier (Rectangle Pro only): Hyper. Hyper + arrow keys then work like Windows' Windows key + arrow shortcuts.
1. **Clear every other shortcut** in Rectangle's settings, by clicking the clear (✕) button in its shortcut box. Rectangle sets many shortcuts by default, and any you don't use can take over a key combination another app relies on. Only the shortcuts above should be left.

[Rectangle Pro](https://rectangleapp.com/pro) and [Superkey](https://superkey.app), by the same developer, [Ryan Hanson](https://ryanhanson.dev), are paid versions with more features. They work the same way. To support the developer, you can buy them, or [sponsor him on GitHub](https://github.com/sponsors/rxhanson) or donate through [rectangleapp.com](https://rectangleapp.com).

If the shortcuts stop working, especially after a macOS update, check that Hyperkey and Rectangle are still on in System Settings > Privacy & Security > Accessibility.

# Day-to-day use

## Switching accounts

Turn on Fast User Switching to switch accounts from the menu bar: System Settings > Control Center > Fast User Switching > Show in Menu Bar.

Both accounts keep running when you switch, but you won't see notifications from the account you're not in.

## Admin tasks from a standard account

- **Installing apps or changing locked settings:** macOS asks for the admin account's name and password.
- **Terminal commands that need sudo:** run `su <admin-account>` in that Terminal window first, then run the command.
