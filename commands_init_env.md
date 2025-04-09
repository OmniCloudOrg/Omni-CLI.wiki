# init_env (src/commands)

Path: `src/commands/init_env.rs`

## Table of Contents

* [struct SshHost](#struct-SshHost)
* [struct CloudConfig](#struct-CloudConfig)
* [struct HostDeploymentStatus](#struct-HostDeploymentStatus)
* [struct ServiceStatus](#struct-ServiceStatus)
* [async fn init_environment](#async-fn-init_environment)
* [async fn list_ssh_hosts](#async-fn-list_ssh_hosts)
* [async fn restart_service](#async-fn-restart_service)
* [async fn view_service_logs](#async-fn-view_service_logs)
* [async fn trigger_backup](#async-fn-trigger_backup)

## Public Items

### struct SshHost

#### Definition

```rust
pub struct SshHost {
    name: String,
    hostname: String,
    username: String,
    password: Option<String>,
    port: u16,
    identity_file: Option<String>,
    is_bastion: bool,
}
```

### struct CloudConfig

#### Definition

```rust
pub struct CloudConfig {
    company_name: String,
    admin_name: String,
    cloud_name: String,
    region: String,
    ssh_hosts: Vec<SshHost>,
    enable_monitoring: bool,
    enable_backups: bool,
    backup_retention_days: u32,
}
```

### struct HostDeploymentStatus

#### Definition

```rust
pub struct HostDeploymentStatus {
    host: String,
    status: String,
    services: Vec<ServiceStatus>,
    current_step: String,
    progress: u8,
    error: Option<String>,
    completed: bool,
}
```

### struct ServiceStatus

#### Definition

```rust
pub struct ServiceStatus {
    name: String,
    status: String,
    uptime: Option<String>,
    cpu: Option<String>,
    memory: Option<String>,
}
```

### async fn init_environment

#### Definition

```rust
    pub async fn init_environment(&self) -> Result<()> {
        let config_dir = "config";
        let config_path = format!("{}/cloud-config.json", config_dir);
        let config = if Path::new(&config_path).exists() {
            println!(
                "\n{}",
                style("📋 Using existing configuration").cyan().bold()
            );
            let config_json =
                fs::read_to_string(&config_path).context("Failed to read configuration file")?;
            let config: CloudConfig =
                serde_json::from_str(&config_json).context("Failed to parse configuration")?;

            // Display summary of loaded configuration
            println!("Company: {}", style(&config.company_name).green());
            println!("Cloud Name: {}", style(&config.cloud_name).green());
            println!("SSH Hosts: {}", style(config.ssh_hosts.len()).green());

            config
        } else {
            println!(
    // ... function definition continues
    // ... function body
}
```

### async fn list_ssh_hosts

#### Definition

```rust
    pub async fn list_ssh_hosts(&self) -> Result<()> {
        let config_path = "config/cloud-config.json";

        if !Path::new(config_path).exists() {
            println!(
                "{}",
                style("No cloud configuration found. Run 'omni init' first.").yellow()
            );
            return Ok(());
        }

        let config_json =
            fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig =
            serde_json::from_str(&config_json).context("Failed to parse configuration")?;

        if config.ssh_hosts.is_empty() {
            println!(
                "{}",
                style("No SSH hosts configured. Run 'omni init' to add hosts.").yellow()
            );
    // ... function body
}
```

### async fn restart_service

#### Definition

```rust
    pub async fn restart_service(&self, host_name: &str, service_name: &str) -> Result<()> {
        let config_path = "config/cloud-config.json";
        let config_json =
            fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig =
            serde_json::from_str(&config_json).context("Failed to parse configuration")?;

        println!(
            "\n{}",
            style(format!(
                "🔄 Restarting service {} on host {}",
                service_name, host_name
            ))
            .cyan()
            .bold()
        );

        match self
            .api_client
            .post::<_, ApiResponse>(
                &format!(
    // ... function definition continues
    // ... function body
}
```

### async fn view_service_logs

#### Definition

```rust
    pub async fn view_service_logs(&self, host_name: &str, service_name: &str) -> Result<()> {
        let config_path = "config/cloud-config.json";
        let config_json =
            fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig =
            serde_json::from_str(&config_json).context("Failed to parse configuration")?;

        println!(
            "\n{}",
            style(format!(
                "📜 Logs for service {} on host {}",
                service_name, host_name
            ))
            .cyan()
            .bold()
        );

        match self
            .api_client
            .get::<ApiResponse>(&format!(
                "/platforms/{}/hosts/{}/services/{}/logs",
    // ... function body
}
```

### async fn trigger_backup

#### Definition

```rust
    pub async fn trigger_backup(&self) -> Result<()> {
        let config_path = "config/cloud-config.json";
        let config_json =
            fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig =
            serde_json::from_str(&config_json).context("Failed to parse configuration")?;

        if !config.enable_backups {
            println!(
                "{}",
                style("Backups are not enabled for this cloud environment.").yellow()
            );
            return Ok(());
        }

        println!(
            "\n{}",
            style("💾 Triggering immediate backup").cyan().bold()
        );

        match self
    // ... function definition continues
    // ... function body
}
```

