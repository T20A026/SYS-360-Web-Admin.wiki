
Query the current environment and output the instance ID's

```aws ec2 describe-instances --query 'Reservations[*].Instances[*].InstanceId' --output text```

Filter for only running:

```aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" --query 'Reservations[*].Instances[*].InstanceId' --output text```

Filter for all instance ID's and their IP's

```aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId, PublicIpAddress]' --output text```

Filter for only Windows Instances:

```
aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" "Name=platform,Values=windows" \
    --query 'Reservations[*].Instances[*].[InstanceId, PublicIpAddress]' \
    --output text
```


