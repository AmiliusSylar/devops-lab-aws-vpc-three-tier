# Submission

Fork URL: https://github.com/AmiliusSylar/devops-lab-aws-vpc-three-tier

## Files to commit

- [ ] `notes.md` with your CIDR plan and the commands you used (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?

**Your answer:**

- Web-tier had the Internet Gateway.
    - App tier had NAT
    - Data had neither, meaning it cannot access the internet. it's very isolated and protects the sensitive data from external networks

"Tags": [
                {
                    "Key": "student",
                    "Value": "amilius"
                },
                {
                    "Key": "Name",
                    "Value": "clippy-app-rt"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                }
            ],
            "VpcId": "vpc-09a1531cdb282f478",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0adda7c8becc5f03b",
            "Routes": [
                {
                    "DestinationCidrBlock": "172.30.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "172.31.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "GatewayId": "igw-026a9b196c392c0a5",
                    "Origin": "CreateRoute",
                    "State": "blackhole"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "default-vpc-public-rtb"
                }
            ],
            "VpcId": "vpc-0c191489f702038c7",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-068e5800a637b710a",
                    "RouteTableId": "rtb-0c9324877c467d216",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0c9324877c467d216",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.0.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-04a381eb7a3020549",
            "OwnerId": "686699774218"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-0e515c34505de07a2",
                    "RouteTableId": "rtb-0cf4f6274c5899ec4",
                    "SubnetId": "subnet-056fd94c4e7aecf5c",
                    "AssociationState": {
                        "State": "associated"
                    }
                },
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-04768bfb5d4b0e8d0",
                    "RouteTableId": "rtb-0cf4f6274c5899ec4",
                    "SubnetId": "subnet-034b06eefea5206d7",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "PropagatingVgws": [],
            "RouteTableId": "rtb-0cf4f6274c5899ec4",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.3.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "clippy-data-rt"
                },
                {
                    "Key": "lab",
                    "Value": "aws-vpc-three-tier"
                },
                {
                    "Key": "student",
                    "Value": "amilius"
                }
            ],

    

### Q2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?

**Your answer:**

 Both called clippy-data, one was security group (stateful), and the other was a custom NACL (stateless). The custom acl protects the entire subnet, as an additional layer of security. 
 The difference is the NACL doesnt automatically return traffic, where as the S-groups do. So internally the subsets can speak back and forth, but externally nothing by anything unpermitted shall be recieved by the NACL.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

PASS  no AWS keys in the repository
Your handle: amilius (the checks look only at resources tagged student=amilius)
== The VPC and its six subnets ==
PASS  exactly one VPC tagged lab=aws-vpc-three-tier and student=amilius, a /16 in private address space
PASS  six subnets, two per tier, tagged Tier = web, app, data
PASS  each tier spans two different availability zones
PASS  subnets are /24 to /26, inside the VPC and do not overlap
PASS  only the web subnets give servers a public IP automatically
== Routes: who can reach the internet ==
PASS  web subnets: 0.0.0.0/0 goes to an internet gateway
PASS  app subnets: 0.0.0.0/0 goes to a NAT Gateway (out, not in)
PASS  data subnets: NO default route at all (no internet gateway, no NAT: not in either direction)
PASS  a NAT Gateway is available and sits in a WEB (public) subnet
PASS  the NAT Gateway and its Elastic IP are tagged student=amilius (the teardown finds them by that tag)
PASS  an internet gateway is attached
== Security groups: each tier trusts only the one in front of it ==
PASS  security groups clippy-web, clippy-app and clippy-data exist
PASS  clippy-web: 80 and 443 from anywhere, nothing else
PASS  clippy-app: port 8000 from the clippy-web group only
PASS  clippy-data: port 5432 from the clippy-app group only
== The network ACL on the data subnets (the second lock) ==
PASS  a custom network ACL is associated with BOTH data subnets
PASS  inbound: TCP 5432 allowed from each app subnet, nothing else allowed
PASS  outbound: the replies (ephemeral ports 1024-65535) allowed to the app subnets only
PASS  no rule allows 0.0.0.0/0 on that ACL

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  no VPC tagged student=amilius
PASS  no NAT Gateway tagged student=amilius (it bills every hour)
PASS  no Elastic IP tagged student=amilius
PASS  no internet gateway, subnet or security group tagged student=amilius

TEARDOWN VERIFIED (4/4) in account 686699774218
