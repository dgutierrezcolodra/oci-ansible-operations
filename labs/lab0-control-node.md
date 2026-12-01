# Lab 0 – Set up the control node

**Role:** everyone · **Time:** 15 min · **Goal:** a control node that can call OCI.

## Steps

1. Use a Linux VM with Python 3.13 or later. For the SSH tasks later, use a VM in the VPC of your VM Cluster.
2. Get the code, at a released tag:

   ```bash
   git clone --branch v2.2.0 https://github.com/dgutierrezcolodra/oci-ansible-operations.git
   cd oci-ansible-operations
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ansible-galaxy collection install -r requirements.yml
   ```

3. Configure the OCI access of **your dev identity**:

   ```bash
   oci setup config          # API key in ~/.oci/config (or use the profile that your administrator gives you)
   ```

4. Test the access, once with the OCI CLI and once with the collection:

   ```bash
   oci os ns get
   ansible localhost -m oracle.oci.oci_object_storage_namespace_facts
   ```

## Expected result

- Both commands return the Object Storage namespace of your tenancy.
- Deprecation warnings about `ansible.module_utils._text` or `six` are expected with `oracle.oci` 5.5.0 on ansible-core 2.22.

## Check

```bash
ansible --version          # ansible-core 2.22 or 2.23
oci --version              # 3.97.1
```
