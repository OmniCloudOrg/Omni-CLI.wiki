# init_env (src/commands)

Path: `src/commands/init_env.rs`

## Table of Contents

* [struct SshHost](#struct-SshHost)
* [struct CloudConfig](#struct-CloudConfig)
* [async fn init_environment](#async-fn-init_environment)
* [async fn list_ssh_hosts](#async-fn-list_ssh_hosts)
* [async fn orchestrator_status](#async-fn-orchestrator_status)

## Public Items

### struct SshHost

#### Definition

```rust
pub struct SshHost {
    name: String,
    hostname: String,
    username: String,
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

### async fn init_environment

#### Definition

```rust
    pub async fn init_environment(&self) -> Result<()> {
        let config_dir = "config";
        let config_path = format!("{}/cloud-config.json", config_dir);
        let config = if Path::new(&config_path).exists() {
            println!("\n{}", style("📋 Using existing configuration").cyan().bold());
            let config_json = fs::read_to_string(&config_path).context("Failed to read configuration file")?;
            let config: CloudConfig = serde_json::from_str(&config_json).context("Failed to parse configuration")?;
            
            // Display summary of loaded configuration
            println!("Company: {}", style(&config.company_name).green());
            println!("Cloud Name: {}", style(&config.cloud_name).green());
            println!("SSH Hosts: {}", style(config.ssh_hosts.len()).green());
            
            config
        } else {
            println!("\n{}", style("🚀 Cloud Environment Configuration").cyan().bold());
            println!("{}", style("This wizard will help you configure your self-hosted cloud environment.").dim());

            // Basic cloud platform configuration
            let company_name: String = Input::with_theme(&self.theme)
                .with_prompt("Company name")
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
            println!("{}", style("No cloud configuration found. Run 'omni init' first.").yellow());
            return Ok(());
        }
        
        let config_json = fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig = serde_json::from_str(&config_json).context("Failed to parse configuration")?;
        
        if config.ssh_hosts.is_empty() {
            println!("{}", style("No SSH hosts configured. Run 'omni init' to add hosts.").yellow());
            return Ok(());
        }
        
        println!("\n{}", style("📡 Configured SSH Hosts").cyan().bold());
        println!("Cloud: {} ({})", style(&config.cloud_name).green(), &config.region);
        
        let display_hosts: Vec<SshHostDisplay> = config.ssh_hosts.iter()
            .map(SshHostDisplay::from)
    // ... function definition continues
    // ... function body
}
```

### async fn orchestrator_status

#### Definition

```rust
    pub async fn orchestrator_status(&self) -> Result<()> {
        let config_path = "config/cloud-config.json";
        
        if !Path::new(config_path).exists() {
            println!("{}", style("No cloud configuration found. Run 'omni init' first.").yellow());
            return Ok(());
        }
        
        let config_json = fs::read_to_string(config_path).context("Failed to read configuration file")?;
        let config: CloudConfig = serde_json::from_str(&config_json).context("Failed to parse configuration")?;
        
        println!("\n{}", style("🔍 OmniOrchestrator Status").cyan().bold());
        println!("Cloud: {} ({})", style(&config.cloud_name).green(), &config.region);
        
        if config.ssh_hosts.is_empty() {
            println!("{}", style("No hosts configured. Run 'omni init' to configure hosts.").yellow());
            return Ok(());
        }
        
        #[derive(Tabled)]
        struct ServiceStatus {
    // ... function body
}
```

