# Máquinas, rede e robôs

O PC do laboratório comanda os robôs, os robôs físicos testam, e o notebook do Roberto edita e roda o que não precisa de ROS. Os fatos desta página foram medidos na task 1; a data de cada um está indicada.

| Máquina | Papel | O que roda |
|---|---|---|
| Notebook do Roberto | Edição, documentação e testes sem ROS | `ruff`, testes de Python puro. Nada pesado |
| PC do laboratório | Comando dos robôs reais | ROS 2 Humble em contêineres Docker, RViz, Nav2 e o Ollama, no próprio PC |
| TurtleBot 4 do INF | Teste no hardware real | ROS 2 Humble no Raspberry Pi; o PC se conecta pela rede. Movimento só com permissão (`docs/contexto/AGENTES.md`, seção 1) |

## 1. Notebook do Roberto (verificado em 2026-11-05)

| Item | Valor |
|---|---|
| SO | Lux 2 (Bellatrix), base Debian trixie/sid. **Não é Ubuntu** |
| CPU | 12 threads (Intel Raptor Lake-P) |
| RAM | 7,4 GiB totais (só cerca de 1,9 GiB livres durante a análise, com o ambiente de trabalho aberto) |
| GPU | Intel UHD (integrada). **Sem NVIDIA/CUDA** |
| Disco | 467 GB, 387 GB livres |
| Docker | 29.9.2, Compose v5.6.1, usuário no grupo `docker` |
| Python | 3.13.3 |
| ROS | não instalado no host |

Consequências:

1. **O limite de 7,4 GiB vale só aqui.** Tudo que for pesado neste notebook roda em container com teto de memória (`docker run --memory=...`). Um `docker build` sem limite já saturou a RAM e travou a máquina.
2. Sem GPU NVIDIA: nada de Isaac Sim nem treino local pesado.
3. O ROS roda dentro de container Ubuntu 22.04 com Humble, e o Python 3.13 do host não interfere.

## 2. PC do laboratório

- Comanda os robôs reais, com o projeto em `~/physical_ai`.
- Imagens Docker da task 1 (`physical-ai`, `physical-ai:base`, `:robo`, `:sim`): o Dockerfile delas está na tag `task1-concluida`.
- O `python3` do sistema não tem `pytest` (25/11).

## 3. Robôs

| Item | `robot1` | `robot3` |
|---|---|---|
| Namespace | `/robot1` | `/robot3` |
| Wi-Fi | `Robotica_Deco` desde 26/11 (`PixelLab-2.4GHz` salvo como reserva) | `Robotica_Deco` |
| IP no Wi-Fi (DHCP) | `192.168.68.54` | `192.168.68.53` |
| Id do Discovery Server | 1 | 3 |
| Série do Raspberry Pi | não anotado | `1000000044bad95f` |
| Conferido no robô | 16/11 (IP novo informado em 26/11, commit `52cb0da`) | 25/11 |

O terceiro robô da task 2 ainda não foi identificado.

Comum aos dois:

| Item | Valor |
|---|---|
| Distro | ROS 2 Humble, Ubuntu 22.04. O PC precisa falar Humble com ele |
| Modo de descoberta | **Discovery Server** (Fast DDS): o servidor roda no próprio robô (`fast-discovery-server -i <id> -p 11811`) |
| `ROS_DOMAIN_ID` | 0 nos dois lados |
| Namespace | Em todos os nós: `<ns>/scan`, `<ns>/battery_state`, `<ns>/dock_status` etc. |
| `cmd_vel` | `geometry_msgs/msg/Twist`, sem carimbo de tempo |
| Endereços internos | `eth0` 192.168.185.3 (cabo), `usb0` 192.168.186.3 (Create 3 em 192.168.186.2). São **iguais em todos os robôs** |

Valores de um robô novo: leia nele `cat /etc/turtlebot4/setup.bash`, `ip -br addr` e `grep '^Serial' /proc/cpuinfo`. Não copie o `setup.bash` de um robô para outro: namespace e id do servidor são diferentes.

## 4. Como o PC se conecta (task 1)

Documentação oficial: [Discovery Server](https://turtlebot.github.io/turtlebot4-user-manual/setup/discovery_server.html).

### Variáveis e flags do contêiner

```bash
# a quantidade de ";" antes do IP é o id do servidor: um ";" = id 1, três = id 3
ROS_DISCOVERY_SERVER=";192.168.68.54:11811;"      # robot1
ROS_DISCOVERY_SERVER=";;;192.168.68.53:11811;"    # robot3
RMW_IMPLEMENTATION=rmw_fastrtps_cpp
FASTDDS_BUILTIN_TRANSPORTS=UDPv4                  # evita o erro open_and_lock_file das portas SHM
ROS_DOMAIN_ID=0
```

- `docker run --network host --ipc host --init`: o DDS precisa alcançar o robô pelo Wi-Fi, o Fast DDS usa memória compartilhada entre contêineres, e o `--init` repassa Ctrl+C e `docker stop` ao programa.
- `ROS_SUPER_CLIENT=True`: no Discovery Server, só um super client lista os tópicos de todos. Era usado apenas para listar e inspecionar.

### Rotas no PC

O robô anuncia pelo DDS todos os endereços dele, inclusive `192.168.185.x` e `192.168.186.x`. Pelo Wi-Fi, o PC responde a esses endereços pelo roteador, os pacotes se perdem, a descoberta não termina e nenhum tópico aparece (medido com `tcpdump` em 16/11). A solução foi rotear as duas sub-redes pelo IP do robô, na conexão Wi-Fi em uso:

```bash
nmcli -t -f NAME,DEVICE connection show --active      # nome da conexão
sudo nmcli connection modify "<conexão>" +ipv4.routes "192.168.186.0/24 <IP do robô> 500, 192.168.185.0/24 <IP do robô> 500"
sudo nmcli connection up "<conexão>"                  # desfazer: -ipv4.routes
```

Como os endereços internos se repetem, cada rota aponta para um só robô: **assim, o PC fala com um robô por vez**.

### Acesso por SSH

- Cabo: IP fixo `192.168.185.10/24` na porta ethernet do PC (perfil `robo-cabo`, com `ipv4.never-default yes`), `ssh ubuntu@192.168.185.3` (apelido `robo`).
- Wi-Fi: `ssh ubuntu@<IP no Wi-Fi>` (apelido `robo-wifi`).
- O `robot1` não se mantinha na rede de 5 GHz `PixelLab-5GHz` (canal 157, invisível para ele; causa não descoberta).
- Mudança de Wi-Fi ou de qualquer configuração no robô exige autorização, um robô por vez. Senhas não ficam no repositório.

## 5. Em aberto no robô e na rede

- [ ] Hipótese H1: no Humble com o `create3_republisher`, o manual diz que as rotas não são mais necessárias. Se valer no nosso firmware, o PC pode falar com os três robôs ao mesmo tempo. Teste só de leitura: remover as rotas e conferir se `odom`, `battery_state` e `dock_status` chegam
- [ ] `robot3`: a Create 3 chegou a 100% de processador com os serviços do PC no ar, e odometria, bateria e doca pararam de aparecer (25/11)
- [ ] A lista de tópicos aparecer não garante que os dados chegam: conferir com `ros2 topic hz` ou `echo`
- [ ] Reserva de DHCP para o IP de cada robô, e reconexão do Wi-Fi após reiniciar
- [ ] Os robôs usam a senha padrão do usuário `ubuntu`
- [ ] Nav2 descartava parte dos scans por atraso, e o AMCL e o Nav2 caíram por perda de heartbeat (23/11); causa desconhecida
- [ ] `mapa_lab_novo` tem cerca de 59,8% de área não mapeada
