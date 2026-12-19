# cooperationAI-ssh-ubuntu-skill.md

Enable humans and AI to jointly control Ubuntu through SSH from Windows PowerShell. The Codex sidebar terminal works better for this.

## Steps

Open two new terminals in the Codex sidebar and name them Terminal A and Terminal B. Replace the usernames and addresses in the commands below with your actual values.

### 1. Connect Terminal A to Ubuntu

```powershell
ssh username@Ubuntu_address
```

After entering the login password, create a shared terminal.

```bash
screen -S shared-terminal
cd working_directory
```

### 2. Generate an SSH key in Terminal B

```powershell
ssh-keygen -t ed25519 -f "$HOME\.ssh\ai_ubuntu"
```

For passphrase-free login, press Enter twice when generating the key.

View the public key and copy its entire contents.

```powershell
Get-Content "$HOME\.ssh\ai_ubuntu.pub"
```

### 3. Add the public key in Terminal A

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Replace the text below with the complete public key you copied.

```bash
printf '\n%s\n' 'paste_complete_public_key' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 4. Verify the connection in Terminal B

```powershell
ssh -o BatchMode=yes -i "$HOME\.ssh\ai_ubuntu" username@Ubuntu_address "screen -ls"
```

If `shared-terminal (Attached)` appears, the connection is successful.

### 5. Have AI control the shared terminal

AI sends commands to Terminal A through a separate SSH connection.

```powershell
ssh -o BatchMode=yes -i "$HOME\.ssh\ai_ubuntu" username@Ubuntu_address "screen -S shared-terminal -p 0 -X stuff `$'pwd\n'"
```

Terminal A displays the commands and their results in real time. Once execution finishes, the user can continue entering commands.

## Daily use

- **Terminal A**: Shared Ubuntu terminal for the human and AI.
- **Terminal B**: Windows SSH configuration and connection testing.
- **AI**: Sends commands to the shared Screen session through a separate SSH connection.
- Both parties should avoid typing commands simultaneously.
- AI should confirm that the shell is idle before sending input and check the results afterward.
- Keep the private key confidential. Restricting access to passphrase-free keys is recommended.
