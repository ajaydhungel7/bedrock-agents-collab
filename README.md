# AWS Bedrock Agents Collaboration Infrastructure

[![Stars](https://img.shields.io/github/stars/ajaydhungel7/bedrock-agents-collab)](https://github.com/ajaydhungel7/bedrock-agents-collab/stargazers)
[![Issues](https://img.shields.io/github/issues/ajaydhungel7/bedrock-agents-collab)](https://github.com/ajaydhungel7/bedrock-agents-collab/issues)

A Terraform-based infrastructure-as-code solution for deploying and managing collaborative AWS Bedrock agents. This project deploys Bedrock agents that collaborate on a workflow.

## Why I built this

One agent with one prompt gets messy fast. I built this to show Bedrock agents collaborating, with each agent owning a clear job, and all of it defined in Terraform. I presented this work at AWS Summit Toronto 2025.

Key decisions I can explain: how agent collaborators are wired, why the knowledge base uses OpenSearch, and how IAM roles keep each agent scoped to what it needs.

Trade-off: more agents means more moving parts to debug. For a simple task, one agent is better. Collaboration earns its cost when the workflow has distinct steps.


## 🚀 Features

- **Multi-Environment Support**: Pre-configured for development, staging, and production environments
- **Modular Architecture**: Reusable Terraform modules for easy maintenance and scalability
- **AWS Bedrock Integration**: Seamless setup of AI agents using AWS Bedrock foundation models
- **Agent Collaboration**: Infrastructure for multiple agents to work together on complex workflows
- **Infrastructure as Code**: Version-controlled, repeatable deployments using Terraform
- **Best Practices**: Follows AWS and Terraform best practices for security and reliability

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- [Terraform](https://www.terraform.io/downloads.html) >= 1.0
- [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate credentials
- AWS Account with Bedrock access enabled
- Basic understanding of AWS Bedrock and AI agents

## 🏗️ Project Structure

```
bedrock-agents-collab/
├── envs/
│   ├── dev/              # Development environment configuration
│   ├── staging/          # Staging environment configuration
│   └── prod/             # Production environment configuration
├── modules/
│   └── bedrock_agent_system/  # Core Bedrock agent infrastructure module
├── .gitignore
├── fitness-2025.txt      # Sample data/knowledge base file
├── strategy.txt          # Sample strategy documentation
└── transfer--2025.txt    # Sample transfer learning data
```

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ajaydhungel7/bedrock-agents-collab.git
   cd bedrock-agents-collab
   ```

2. **Configure AWS credentials**
   ```bash
   aws configure
   ```

3. **Initialize Terraform**
   ```bash
   cd envs/dev  # or staging/prod
   terraform init
   ```

## 🚦 Usage

### Deploy to Development Environment

```bash
cd envs/dev
terraform plan
terraform apply
```

### Deploy to Production Environment

```bash
cd envs/prod
terraform plan
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

## 🔧 Configuration

### Environment Variables

Create a `terraform.tfvars` file in your chosen environment directory:

```hcl
# Example configuration
aws_region = "us-east-1"
environment = "dev"
project_name = "bedrock-agents-collab"

# Agent configuration
agent_model_id = "anthropic.claude-v2"
agent_instructions = "Your agent instructions here"
```

### Module Customization

The `bedrock_agent_system` module can be customized with various parameters:

```hcl
module "bedrock_agents" {
  source = "../../modules/bedrock_agent_system"
  
  # Your custom parameters
  agent_name = "collaborative-agent"
  knowledge_base_files = ["fitness-2025.txt", "strategy.txt"]
  # Additional parameters...
}
```

## 📚 Documentation

For detailed information about AWS Bedrock agents, refer to:

- [AWS Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Ajay Dhungel**
- GitHub: [@ajaydhungel7](https://github.com/ajaydhungel7)
- LinkedIn: [Ajay Dhungel](https://linkedin.com/in/ajaydhungel7)
- Website: [ajaydhungel.me](https://ajaydhungel.me)

## 🙏 Acknowledgments

- AWS Bedrock team for the amazing AI capabilities
- Terraform community for excellent IaC tools
- All contributors who help improve this project

## 📧 Support

For questions or support, please:
- Open an issue on GitHub
- Contact: dhungelajay@gmail.com

## 🔒 Security

If you discover a security vulnerability, please send an email to dhungelajay@gmail.com. All security vulnerabilities will be promptly addressed.

---

⭐ If you find this project useful, please consider giving it a star!