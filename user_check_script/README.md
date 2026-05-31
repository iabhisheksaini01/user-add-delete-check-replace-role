# User Check Ansible Role

Enterprise-grade, fully dynamic Ansible role to verify user existence on macOS and Linux hosts.

---

## Project Structure

```
user_check_script/
├── ansible.cfg
├── site.yml          ← sirf CHECK karo
├── add.yml           ← users ADD karo, phir check
├── replace.yml       ← list REPLACE karo, phir check
├── delete.yml        ← users DELETE karo, phir check
├── inventory/
│   └── hosts.yml
└── roles/
    └── user_check/
        ├── defaults/main.yml
        └── tasks/
            ├── main.yml          ← main entry point
            └── manage_users.yml  ← add/replace/delete logic
```

---

## Playbook Commands — Full Control from CLI

### ✅ CHECK — Default users list se check karo
```bash
ansible-playbook site.yml
```

### ✅ CHECK — Apne users pass karo directly
```bash
ansible-playbook site.yml -e '{"users_to_check": ["alice", "bob", "root"]}'
```

---

### ➕ ADD — Existing list mein naye users add karo, phir check
```bash
ansible-playbook add.yml -e '{"users_to_add": ["alice", "bob"]}'
```

```bash
# specific host pe add karo
ansible-playbook add.yml -e '{"users_to_add": ["deploy"]}' -l server1
```

---

### 🔄 REPLACE — Poori list replace karo naye users se, phir check
```bash
ansible-playbook replace.yml -e '{"users_to_replace": ["alice", "root"]}'
```

```bash
# sirf ek user check karna ho
ansible-playbook replace.yml -e '{"users_to_replace": ["deploy"]}'
```

---

### ❌ DELETE — Specific users ko list se hatao, phir check
```bash
ansible-playbook delete.yml -e '{"users_to_delete": ["ghost_user"]}'
```

```bash
# multiple users hatao
ansible-playbook delete.yml -e '{"users_to_delete": ["ghost_user", "old_user"]}'
```

---

## Other Useful Options

### Fail karo agar koi user missing ho
```bash
ansible-playbook site.yml -e 'fail_on_missing=true'
```

### Specific host pe run karo
```bash
ansible-playbook site.yml --limit server1
ansible-playbook add.yml -e '{"users_to_add": ["alice"]}' --limit webservers
```

### Reports kitne rakhne hain (default: 3)
```bash
ansible-playbook site.yml -e 'report_keep_count=5'
```

---

## Variables Reference

| Variable               | Default   | Description                                       |
|------------------------|-----------|---------------------------------------------------|
| `users_to_check`       | see below | List of users to verify (set in defaults)         |
| `fail_on_missing`      | `false`   | Fail play if any user does not exist              |
| `report_keep_count`    | `3`       | How many JSON reports to keep per host            |
| `report_retention_days`| `0`       | Delete reports older than N days (0 = disabled)   |
| `enable_add_users`     | `false`   | Auto-set by add.yml — don't set manually          |
| `users_to_add`         | `[]`      | Users to append to check list (pass via -e)       |
| `enable_replace_users` | `false`   | Auto-set by replace.yml — don't set manually      |
| `users_to_replace`     | `[]`      | Users to replace entire list with (pass via -e)   |
| `enable_delete_users`  | `false`   | Auto-set by delete.yml — don't set manually       |
| `users_to_delete`      | `[]`      | Users to remove from check list (pass via -e)     |

---

## Default users_to_check (in defaults/main.yml)

```yaml
users_to_check:
  - root
  - abhishek
  - ghost_user
  - daemon
```

To permanently change the default list, edit `roles/user_check/defaults/main.yml`.

---

## FQCN Modules Used

| Module                     | Purpose                        |
|----------------------------|--------------------------------|
| `ansible.builtin.assert`   | Input validation               |
| `ansible.builtin.setup`    | Gather OS and date facts       |
| `ansible.builtin.getent`   | Query `/etc/passwd` (Linux)    |
| `ansible.builtin.command`  | Run `dscl` (macOS)             |
| `ansible.builtin.set_fact` | Build result structures        |
| `ansible.builtin.debug`    | Print report to terminal       |
| `ansible.builtin.copy`     | Save JSON report to disk       |
| `ansible.builtin.find`     | Find old reports for cleanup   |
| `ansible.builtin.file`     | Delete old reports / make dirs |
| `ansible.builtin.fail`     | Fail on missing users          |
| `ansible.builtin.include_tasks` | Modular task inclusion    |
