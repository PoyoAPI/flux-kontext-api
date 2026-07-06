# Flux Kontext cURL Examples

Use these requests to submit a Flux Kontext task and poll for the result.

## Generate

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "flux-kontext-pro",
  "input": {
    "prompt": "A realistic product photo of a compact ceramic lantern on a neutral studio table, warm internal glow, soft shadows, no text, no logo, no watermark.",
    "size": "16:9",
    "resolution": "1K"
  }
}'
```

Store the returned `data.task_id`, then poll:

```bash
curl --fail-with-body --request GET \
  --url "$POYO_BASE_URL/api/generate/status/task-unified-example" \
  --header "Authorization: Bearer $POYO_API_KEY"
```

## Image Edit Draft

```json
{
  "model": "flux-kontext-pro-edit",
  "input": {
    "prompt": "Keep the same object and camera angle, change the background to a clean daylight desk scene, preserve material details, no text, no logo, no watermark.",
    "image_urls": ["https://example.com/source-image.png"],
    "size": "16:9",
    "resolution": "1K"
  }
}
```

## Expected Submit Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-07-06T08:00:00"
  }
}
```

## Expected Status Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "progress": 100,
    "files": [
      {
        "file_url": "https://storage.poyo.ai/generated/output-file",
        "file_type": "media"
      }
    ],
    "error_message": null
  }
}
```
