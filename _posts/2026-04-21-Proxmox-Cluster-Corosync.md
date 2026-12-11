---
tags:
  - proxmox
---
# Proxmox com 2 nós: evitando o susto do modo somente leitura.

Eu criei um cluster com 2 servidores e a primeira vez tomei um susto.
Eu juntei o servidor de produção com o servidor de lab. Quando desliguei o lab, meu servidor entrou em modo somente leitura.
Então, para que você não passe por esse susto, vou explicar algumas coisas.

## Como voltar o servidor ao "normal"
### Verificando o status do cluster

Antes de sair mexendo, vale entender o status que o cluster.
O comando abaixo mostra o estado atual do quórum, quantos votos existem, quantos nós estão online e quem é o nó local.

```
pvecm status
```

A saída traz campos como `Quorum information`, `Expected votes`, `Total votes` e `Nodes`. Se `Total votes` for menor que `Expected votes`, o cluster perdeu quórum e entra em modo somente leitura. É exatamente o susto que descrevi no começo.

### TL;DR A solução rápida (paliativo)

```
pvecm expected 1
```

Isso diz que o cluster funciona com apenas 1 voto, o voto do servidor ativo.

> Isso só deve ser feito quando você tem certeza absoluta de que o outro nó está down, e não apenas inacessível, você não tem risco de  split-brain ser um problema, como quando não usa HA.

Lembre-se: é um paliativo. Quando o outro nó voltar, restaure o valor esperado com `pvecm expected 2`.

## Como prevenir

### O que é Quórum

O quórum é o número mínimo de votos que um sistema distribuído precisa obter para ter permissão de executar uma operação.
No Proxmox, cada nó do cluster recebe 1 voto por padrão. Quando acontece uma partição de rede, as mudanças de estado exigem que a maioria dos nós esteja online. Se o cluster perde o quórum, ele muda para o modo somente leitura.
É exatamente esse mecanismo que impede dois lados de um cluster de acreditarem que são o líder ao mesmo tempo, evitando o famoso split-brain.
### two_node

Use no `corosync.conf` a flag `two_node: 1`

> **Atenção**: só é seguro se você não usa HA e aceita o risco de split-brain.

Diria que isso teria me salvado e é a solução mais preguiçosa que existe. Serve exclusivamente para 2 servidores.

`cat /etc/pve/corosync.conf`
```
...
quorum {
  provider: corosync_votequorum
  two_node: 1
}
...
```

### [Quorum Device \(QDevice\)](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_corosync_external_vote_support)

O QDevice é um servidor extra só para desempate do voto quando o cluster perde nós ou se divide na rede.
A solução mais elegante é colocar um PC leve ou um container na rede.
O servidor que conseguir falar com ele é o que está online.
Pode colocar isso em um **Raspberry Pi** ou dentro do roteador **MikroTik**.
> Em breve vou criar um QDevice no MikroTik e publicar aqui.

##  [Redundância de rede](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#pvecm_redundancy)

Meus 2 servidores usam placas de 10Gb e 1Gb.
A questão é que, uma vez, o cabo 10Gb em uma manutenção desastrosa do rack soltou. Eu tinha uma alternativa mas ela não estava adequadamente configurada.
Então agora eu recomendo que no seu arquivo do cluster, deixe todas as opções de rede configuradas, ao menos saiba que é possível e decida não usar se for seu caso.

`cat /etc/pve/corosync.conf`
```
...
nodelist {
  node {
    name: servidor01
    nodeid: 1
    quorum_votes: 1
    ring0_addr: 192.168.xxx.x1
    ring1_addr: 192.168.yyy.x1
  }
  node {
    name: servidor02
    nodeid: 2
    quorum_votes: 1
    ring0_addr: 192.168.xxx.x2
    ring1_addr: 192.168.yyy.x2
  }
}
...
```
> Coloque no ring0_addr a rede que gostaria que fosse a principal. A ordem padrão pode ser alterada pelo parametro knet_link_priority.