# Run the dashboard with local Ollama

Use the same EC2 that runs the dashboard. No Bedrock or AgentCore setup is needed for this mode. The dashboard still queries AWS for EC2, ALB, SSM, S3 and IAM. Web API calls still target us-east-1.

For an existing deployment, copy this package's updated `app.py` over the copy in your existing repository checkout. Preserve the running instance's existing `.env`. Run the following on the agent EC2 in that checkout.

## Start the local model

Start with a host that has about 4 GiB RAM or more and at least 5 GiB free disk. This is a starting size for the demo. On a small instance, run `free -h` and `df -h /` first.

```bash
sudo docker network create aws-agent-net
sudo docker run -d --name ollama --restart unless-stopped \
  --network aws-agent-net -e OLLAMA_NO_CLOUD=1 \
  -v ollama-models:/root/.ollama ollama/ollama
sudo docker exec ollama ollama pull qwen2.5:1.5b
sudo docker exec ollama ollama run qwen2.5:1.5b 'Reply with OK'
```

Ollama is reachable from the dashboard on the Docker network. No host port or security group rule for 11434 is needed.

## Rebuild the dashboard

Add these three entries to the existing `.env` (replace any duplicates):

```dotenv
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://ollama:11434
OLLAMA_MODEL=qwen2.5:1.5b
```

Build before stopping the existing container. These commands bind the GUI to localhost for SSH or Session Manager port forwarding.

```bash
sudo docker build -t ai-agent-support-aws-services .
sudo docker stop aws-support
sudo docker rm aws-support
sudo docker run -d --name aws-support --restart unless-stopped \
  --network aws-agent-net --env-file .env \
  -p 127.0.0.1:8501:8501 ai-agent-support-aws-services
sudo docker exec aws-support python -c 'import urllib.request; print(urllib.request.urlopen("http://ollama:11434/api/tags", timeout=10).read().decode())'
```

Open the dashboard through your tunnel at http://localhost:8501. Try `Check us-east-1 web service status` and `List S3 buckets`. Start or stop operations still require explicit approval. If the model fails to load or is slow, check `sudo docker logs --tail 50 ollama` and `free -h`.
