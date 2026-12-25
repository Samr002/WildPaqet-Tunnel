# Graph Report - WildPaqet-Tunnel  (2026-12-25)

## Corpus Check
- 6 files · ~51,530 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 373 nodes · 1168 edges · 16 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `fb548c09`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- wildpaqet.sh
- paqet-manager6-0.sh
- paqet-manager5-1.sh
- WildPaqet Tunnel
- paqet-manager3-8.sh
- pause
- print_error
- print_step
- print_warning
- print_success
- configure_client
- uninstall_paqet
- main_menu
- manage_single_service
- test_paqet_tunnel
- ensure_manager_command

## God Nodes (most connected - your core abstractions)
1. `print_success()` - 44 edges
2. `pause()` - 41 edges
3. `print_error()` - 40 edges
4. `print_step()` - 30 edges
5. `print_info()` - 27 edges
6. `print_error()` - 26 edges
7. `print_success()` - 25 edges
8. `print_warning()` - 25 edges
9. `show_banner()` - 24 edges
10. `show_banner()` - 23 edges

## Surprising Connections (you probably didn't know these)
- `configure_iptables()` --calls--> `print_step()`  [EXTRACTED]
  paqet-manager6-0.sh → paqet-manager6-0.sh  _Bridges community 6 → community 10_
- `install_dependencies()` --calls--> `print_step()`  [EXTRACTED]
  paqet-manager6-0.sh → paqet-manager6-0.sh  _Bridges community 6 → community 12_
- `test_paqet_tunnel()` --calls--> `print_step()`  [EXTRACTED]
  paqet-manager6-0.sh → paqet-manager6-0.sh  _Bridges community 6 → community 14_
- `manage_single_service()` --calls--> `print_success()`  [EXTRACTED]
  paqet-manager6-0.sh → paqet-manager6-0.sh  _Bridges community 6 → community 13_
- `install_dependencies()` --calls--> `print_warning()`  [EXTRACTED]
  paqet-manager6-0.sh → paqet-manager6-0.sh  _Bridges community 10 → community 12_

## Import Cycles
- None detected.

## Communities (16 total, 0 thin omitted)

### Community 0 - "wildpaqet.sh"
Cohesion: 0.04
Nodes (52): BACKUP_DIR, BIN_DIR, BLUE, BOT_CONFIG_DIR, BOT_CONFIG_FILE, BOT_LOG_FILE, BOT_SCRIPT, BOT_SERVICE (+44 more)

### Community 1 - "paqet-manager6-0.sh"
Cohesion: 0.04
Nodes (47): BACKUP_DIR, BACKUP_LIMITS, BACKUP_SYSCTL, BIN_DIR, BLUE, COMMON_PORTS, CONFIG_DIR, CYAN (+39 more)

### Community 2 - "paqet-manager5-1.sh"
Cohesion: 0.16
Nodes (45): add_auto_restart_cronjob(), check_dependencies(), check_port_conflict(), check_root(), clean_config_name(), clean_port_list(), compare_floats(), configure_client() (+37 more)

### Community 3 - "WildPaqet Tunnel"
Cohesion: 0.05
Nodes (35): 1) Launch (root), 2) Kharej, 3) Iran, 4) Daily use, Architecture, Credits, Defaults (v7.1), WildPaqet Tunnel (+27 more)

### Community 4 - "paqet-manager3-8.sh"
Cohesion: 0.23
Nodes (34): add_auto_restart_cronjob(), check_port_conflict(), check_root(), configure_client(), configure_iptables(), configure_server(), create_systemd_service(), detect_arch() (+26 more)

### Community 5 - "pause"
Cohesion: 0.18
Nodes (27): add_nat_forward_all_ports(), add_nat_forward_multi_port(), change_block_all_services(), change_conn_all_services(), change_mode_all_services(), compare_floats(), delete_all_tunnels(), ensure_ip_forwarding() (+19 more)

### Community 6 - "print_error"
Cohesion: 0.33
Nodes (25): apply_kernel_optimizations(), detect_arch(), install_bbr_legacy(), install_dns_finder(), install_manager_script(), install_mirror_selector(), install_paqet(), manage_all_services() (+17 more)

### Community 7 - "print_step"
Cohesion: 0.26
Nodes (22): apply_kernel_optimizations(), check_dependencies(), detect_arch(), detect_os(), get_latest_paqet_version(), install_bbr_legacy(), install_dependencies(), install_dns_finder() (+14 more)

### Community 8 - "print_warning"
Cohesion: 0.21
Nodes (19): add_auto_restart_cronjob(), apply_connection_protection(), check_port_conflict(), clean_config_name(), clean_port_list(), cleanup_paqet_iptables_from_configs(), configure_client(), configure_iptables() (+11 more)

### Community 9 - "print_success"
Cohesion: 0.24
Nodes (15): add_socks5_to_client(), create_bot_script(), create_bot_service(), detect_socks5_proxy(), init_bot_config(), load_bot_config(), normalize_host_for_compare(), print_input() (+7 more)

### Community 10 - "configure_client"
Cohesion: 0.29
Nodes (14): add_auto_restart_cronjob(), check_port_conflict(), clean_config_name(), clean_port_list(), configure_client(), configure_iptables(), configure_server(), create_systemd_service() (+6 more)

### Community 11 - "uninstall_paqet"
Cohesion: 0.28
Nodes (9): cleanup_kernel_optimizations_silent(), cleanup_wildpaqet_bot_silent(), get_service_details(), manage_cronjob(), manage_services(), manage_single_service(), remove_cronjob(), uninstall_paqet() (+1 more)

### Community 12 - "main_menu"
Cohesion: 0.40
Nodes (6): check_dependencies(), check_root(), detect_os(), install_dependencies(), main_menu(), paqet-manager6-0.sh script

### Community 13 - "manage_single_service"
Cohesion: 0.50
Nodes (5): get_service_details(), manage_cronjob(), manage_services(), manage_single_service(), view_cronjob()

### Community 14 - "test_paqet_tunnel"
Cohesion: 0.50
Nodes (4): compare_floats(), extract_ping_stats(), test_paqet_tunnel(), validate_ip()

### Community 15 - "ensure_manager_command"
Cohesion: 0.50
Nodes (4): check_root(), ensure_manager_command(), is_manager_binary_ok(), wildpaqet.sh script

## Knowledge Gaps
- **98 isolated node(s):** `RED`, `GREEN`, `YELLOW`, `CYAN`, `BLUE` (+93 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 132 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `print_success()` connect `print_success` to `wildpaqet.sh`, `pause`, `print_step`, `print_warning`, `uninstall_paqet`, `ensure_manager_command`?**
  _High betweenness centrality (0.004) - this node is a cross-community bridge._
- **What connects `RED`, `GREEN`, `YELLOW` to the rest of the system?**
  _98 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `wildpaqet.sh` be split into smaller, more focused modules?**
  _Cohesion score 0.037037037037037035 - nodes in this community are weakly interconnected._
- **Should `paqet-manager6-0.sh` be split into smaller, more focused modules?**
  _Cohesion score 0.04081632653061224 - nodes in this community are weakly interconnected._
- **Should `WildPaqet Tunnel` be split into smaller, more focused modules?**
  _Cohesion score 0.05405405405405406 - nodes in this community are weakly interconnected._