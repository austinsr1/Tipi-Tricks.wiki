```markdown
# Duplicati Backups

This document guides you through the process of installing Duplicati from a .deb file, configuring it, and ensuring backups from Tipi Tricks are enabled.

## Step 1: Install Duplicati

1. **Download the Duplicati .deb package**:
   Download the latest Duplicati .deb package from the [Duplicati website](https://www.duplicati.com/download).

2. **Install the .deb package**:
   ```bash
   sudo dpkg -i duplicati_*.deb
   ```

3. **Fix missing dependencies**:
   ```bash
   sudo apt-get install -f
   ```

   Alternatively, you can use `gdebi` to install the package and its dependencies in one step:
   ```bash
   sudo apt-get install -y gdebi
   sudo gdebi duplicati_*.deb
   ```

## Step 2: Edit Configuration

1. **Edit `/etc/default/duplicati`**:
   Open the configuration file in your preferred text editor:
   ```bash
   sudo nano /etc/default/duplicati
   ```

2. **Change the `DAEMON_OPTS` value**:
   Find the line starting with `DAEMON_OPTS` and change it to:
   ```plaintext
   DAEMON_OPTS="--webservice-interface=any"
   ```

3. **Save and close the file**:
   Press `CTRL+O` to save and `CTRL+X` to exit.

4. **Restart the Duplicati service**:
   ```bash
   sudo systemctl restart duplicati
   ```

## Step 3: Enable Backups from Tipi Tricks

1. **Navigate to the Tipi Tricks directory**:
   ```bash
   cd /path/to/tipi-tricks
   ```

2. **Enable backups**:
   ```bash
   ./tipi-tricks backup tipi-backup enable
   ```

## Step 4: Set Up Duplicati

1. **Access Duplicati Web Interface**:
   Open your web browser and go to `http://localhost:8200` (or your server's IP address if accessing remotely).

2. **Create a New Backup Job**:
   - Click on **Add backup**.
   - Choose **Configure a new backup**.
   - Enter a name for your backup job and optionally a description.

3. **Select Source Data**:
   - For the source data, choose the directory: `/runtipi/backups/`.

4. **Choose Destination**:
   - Select the type of destination storage you want to use (e.g., SFTP, WebDAV, Google Drive, etc.).
   - Enter the necessary credentials and details for your remote SFTP server.

### Example SFTP Configuration:
   - **Server**: `sftp.example.com`
   - **Port**: `22`
   - **Path**: `/path/to/backup/destination/`
   - **Username**: `your_username`
   - **Password**: `your_password`

5. **Configure the Schedule and Options**:
   - Set the backup schedule as per your requirements.
   - Configure any advanced options if needed.

6. **Save and Run the Backup**:
   - Save the backup configuration.
   - Run the backup job to ensure everything is set up correctly.

## Conclusion

You have now installed Duplicati, configured it to run on your system, enabled Tipi Tricks backups, and set up a backup job to store your data on a remote SFTP server. Regularly check your backups to ensure data integrity and adjust the settings as needed.

```

This document provides a step-by-step guide to installing and configuring Duplicati, editing necessary configuration files, enabling Tipi Tricks backups, and setting up a Duplicati backup job with examples for an SFTP server.