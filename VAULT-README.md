# Ansible Vault

Never commit Slack webhook URLs or credentials in plaintext.

Create an encrypted variables file locally:

ansible-vault create group_vars/vault.yml

Add:
alertmanager_slack_webhook_url: "YOUR_SLACK_WEBHOOK_URL"

Then run the playbook with:
ansible-playbook playbooks/configure-workers.yml --ask-vault-pass

Ensure vault.yml is encrypted before committing.
