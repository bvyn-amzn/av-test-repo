# Autonomous Vehicle Fleet Orchestration - Multi-Region Infrastructure Architecture

This diagram shows the complete AWS multi-region infrastructure for the autonomous vehicle fleet orchestration system with DynamoDB Global Tables.

```mermaid
graph TB
    %% Primary Region
    subgraph Primary["Primary Region (us-west-2) - ACTIVE"]
        Internet1([Internet]) --> ALB1[Application Load Balancer]
        
        subgraph VPC1["VPC (10.0.0.0/16)"]
            IGW1[Internet Gateway]
            
            subgraph PublicAZ1["Public Subnet AZ1"]
                NAT1[NAT Gateway 1]
            end
            
            subgraph PublicAZ2["Public Subnet AZ2"]
                NAT2[NAT Gateway 2]
            end
            
            subgraph PrivateAZ1["Private Subnet AZ1"]
                ECS1[ECS Tasks AZ1]
            end
            
            subgraph PrivateAZ2["Private Subnet AZ2"]
                ECS2[ECS Tasks AZ2]
            end
            
            subgraph ECSCluster1["ECS Fargate Cluster"]
                FleetService1[Fleet Service<br/>2 tasks]
                JobService1[Job Service<br/>2 tasks]
                Dashboard1[Dashboard<br/>2 tasks]
                CarSimulator1[Car Simulator<br/>1 task]
            end
        end
        
        subgraph CloudWatch1["CloudWatch Logs"]
            Logs1[Service Logs]
        end
        
        subgraph Kinesis1["Kinesis Streams"]
            JobEvents[Job Events Stream]
            VehicleTelemetry[Vehicle Telemetry Stream]
        end
    end
    
    %% Secondary Region
    subgraph Secondary["Secondary Region (us-west-1) - STANDBY"]
        Internet2([Internet]) --> ALB2[Application Load Balancer]
        
        subgraph VPC2["VPC (10.0.0.0/16)"]
            IGW2[Internet Gateway]
            
            subgraph PublicAZ3["Public Subnet AZ1"]
                NAT3[NAT Gateway 1]
            end
            
            subgraph PublicAZ4["Public Subnet AZ2"]
                NAT4[NAT Gateway 2]
            end
            
            subgraph PrivateAZ3["Private Subnet AZ1"]
                ECS3[ECS Tasks AZ1]
            end
            
            subgraph PrivateAZ4["Private Subnet AZ2"]
                ECS4[ECS Tasks AZ2]
            end
            
            subgraph ECSCluster2["ECS Fargate Cluster"]
                FleetService2[Fleet Service<br/>0 tasks]
                JobService2[Job Service<br/>0 tasks]
                Dashboard2[Dashboard<br/>0 tasks]
                CarSimulator2[Car Simulator<br/>0 tasks]
            end
        end
        
        subgraph CloudWatch2["CloudWatch Logs"]
            Logs2[Service Logs]
        end
    end
    
    %% Global Services
    subgraph Global["Global Services"]
        subgraph DynamoDB["DynamoDB Global Tables"]
            VehiclesTable[Vehicles Table<br/>PRIMARY: us-west-2<br/>REPLICA: us-west-1]
            JobsTable[Jobs Table<br/>PRIMARY: us-west-2<br/>REPLICA: us-west-1]
        end
        
        subgraph ECR["ECR with Replication"]
            FleetECR[fleet-service]
            JobECR[job-service]
            DashECR[dashboard]
            CarECR[car-simulator]
        end
    end
    
    %% Connections - Primary Region
    ALB1 --> FleetService1
    ALB1 --> JobService1
    ALB1 --> Dashboard1
    
    IGW1 --> ALB1
    IGW1 --> NAT1
    IGW1 --> NAT2
    
    NAT1 --> ECS1
    NAT2 --> ECS2
    
    ECS1 --> ECSCluster1
    ECS2 --> ECSCluster1
    
    FleetService1 --> VehiclesTable
    JobService1 --> JobsTable
    CarSimulator1 --> VehiclesTable
    CarSimulator1 --> JobsTable
    
    FleetService1 --> Logs1
    JobService1 --> Logs1
    Dashboard1 --> Logs1
    CarSimulator1 --> Logs1
    
    JobService1 --> JobEvents
    CarSimulator1 --> VehicleTelemetry
    
    %% Connections - Secondary Region
    ALB2 --> FleetService2
    ALB2 --> JobService2
    ALB2 --> Dashboard2
    
    IGW2 --> ALB2
    IGW2 --> NAT3
    IGW2 --> NAT4
    
    NAT3 --> ECS3
    NAT4 --> ECS4
    
    ECS3 --> ECSCluster2
    ECS4 --> ECSCluster2
    
    FleetService2 -.-> VehiclesTable
    JobService2 -.-> JobsTable
    CarSimulator2 -.-> VehiclesTable
    CarSimulator2 -.-> JobsTable
    
    FleetService2 --> Logs2
    JobService2 --> Logs2
    Dashboard2 --> Logs2
    CarSimulator2 --> Logs2
    
    %% Global Table Replication
    VehiclesTable -.Native Replication.-> VehiclesTable
    JobsTable -.Native Replication.-> JobsTable
    
    %% ECR Replication
    FleetECR -.Image Replication.-> FleetECR
    JobECR -.Image Replication.-> JobECR
    DashECR -.Image Replication.-> DashECR
    CarECR -.Image Replication.-> CarECR
    
    %% Styling
    classDef primary fill:#e8f4f8,stroke:#1a73e8,stroke-width:3px,color:#000
    classDef secondary fill:#9e9e9e,stroke:#616161,stroke-width:3px,color:#fff
    classDef global fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    classDef active fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff
    classDef standby fill:#757575,stroke:#424242,stroke-width:2px,color:#fff
    
    class Primary,VPC1,ECSCluster1 primary
    class Secondary,VPC2,ECSCluster2 secondary
    class Global,DynamoDB,ECR,Kinesis1 global
    class FleetService1,JobService1,Dashboard1,CarSimulator1 active
    class FleetService2,JobService2,Dashboard2,CarSimulator2 standby
```

## Multi-Region Architecture Overview

### Deployment Strategy

**Primary Region (us-west-2)**: Active deployment with all services running
- Fleet Service: 2 tasks
- Job Service: 2 tasks  
- Dashboard: 2 tasks
- Car Simulator: 1 task

**Secondary Region (us-west-1)**: Standby deployment with infrastructure ready but services scaled to 0
- All services: 0 tasks (ready for failover)
- Infrastructure fully provisioned
- Can be activated by scaling up task counts

### Data Replication

**DynamoDB Global Tables**:
- Native AWS-managed multi-region replication
- Sub-second replication latency
- Automatic conflict resolution
- Both regions can read/write (active-active capable)
- Currently configured as active-standby

**ECR Image Replication**:
- Automatic cross-region image replication
- Ensures container images available in both regions
- Supports rapid failover without image pulls from primary region

### Disaster Recovery Metrics

- **RTO (Recovery Time Objective)**: ~5 minutes
  - Time to scale up secondary region services
  - DNS failover (if Route53 configured)
  
- **RPO (Recovery Point Objective)**: <1 second
  - DynamoDB Global Tables provide near real-time replication
  - Minimal data loss in failover scenario

### Failover Process

1. Detect primary region failure
2. Scale up secondary region ECS services (0 → desired count)
3. Update DNS/Route53 to point to secondary ALB (if configured)
4. Services connect to local DynamoDB replica
5. System operational in secondary region

### Core Components

1. **VPC Network**: Multi-AZ setup in both regions with public and private subnets
2. **Application Load Balancers**: One per region for traffic distribution
3. **ECS Fargate Clusters**: Containerized microservices in both regions
4. **DynamoDB Global Tables**: Multi-region NoSQL database with native replication
5. **CloudWatch**: Regional logging for all services
6. **Kinesis Streams**: Real-time data streaming (primary region)

### Services

- **Fleet Service** (Port 8081): Manages vehicle fleet operations
- **Job Service** (Port 8080): Handles job assignment and tracking
- **Dashboard** (Port 3000): Web interface for monitoring
- **Car Simulator**: Background service simulating vehicle behavior

### Security

- Security groups restrict traffic between components
- IAM roles provide least-privilege access to AWS services
- Private subnets isolate application components from direct internet access
- Encryption at rest for DynamoDB tables
- Encryption in transit for all service communication

### High Availability

- Multi-AZ deployment within each region (2 AZs)
- Multi-region deployment for disaster recovery
- NAT Gateways in each AZ for outbound internet access
- Load balancers distribute traffic across healthy instances
- Auto-scaling policies for ECS services based on CPU utilization
