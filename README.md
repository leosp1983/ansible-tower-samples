# ansible-tower-samples

Playbook de exemplo usado para validar a conexão de um novo Job Template no Ansible Tower/AAP (projeto SCM + inventário + credencial).

## Uso

```bash
ansible-playbook hello_world.yml
```

Executa uma única task de `debug` que imprime "Hello World!" em todos os hosts do inventário — útil como smoke test ao configurar um projeto novo no Tower/AAP.
