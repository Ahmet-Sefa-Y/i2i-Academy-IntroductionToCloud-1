# Introduction to Cloud

This project was completed as part of the i2i Academy Introduction to Cloud homework.

## Objective

The objective was to create a Linux virtual machine on a cloud provider, test connectivity using ping, connect to the machine through SSH, and create a text file.

## Cloud Provider

- Google Cloud Platform (GCP)
- Compute Engine
- Debian GNU/Linux VM
- Machine type: e2-micro
- Region: us-central1

## Repository Contents

- `create_hello.sh`: A Bash script that creates `hello.txt`, lists the file, and displays its content.

## Completed Tasks

- Created a cloud virtual machine named `i2i-cloud-vm`.
- Verified connectivity to the VM's public IP address using the `ping` command.
- Connected to the VM through SSH.
- Created and verified a text file named `hello.txt`.

## Script Usage

Run the script in a Linux terminal:

```bash
chmod +x create_hello.sh
./create_hello.sh
```

## Expected Output

```text
Hello i2i Academy!
```
