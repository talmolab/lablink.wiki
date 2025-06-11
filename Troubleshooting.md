# Troubleshooting LabLink Deployments

## Docker Permission Error

```text
permission denied while trying to connect to the Docker daemon socket
```

### Solution:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

Or use `sudo docker ...` commands.

---

## Can't SSH to Instance

- Ensure correct PEM key is used
- Instance must have port 22 open in its security group
- Check EC2 public IP from Terraform output

---

## Flask Server Not Responding

- Check container logs:
  ```bash
  sudo docker ps
  sudo docker logs <container_id>
  ```

- Test with:
  ```bash
  curl localhost:80
  ```

You should see the HTML page for the Flask app.

---

## VM Not Spawning

- Check the allocator container logs
- Verify AWS credentials (access key, secret, token) are passed into the container
- Confirm that `terraform apply` was triggered inside the container
