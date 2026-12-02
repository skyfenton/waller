# Waller

Full-stack app that replaces walls in user-uploaded images
with custom textures using an image segmentation model
([mask2former-swin-large-ade-semantic](https://huggingface.co/facebook/mask2former-swin-large-ade-semantic)).

(Screenshots coming soon)

## Notes
Currently refactoring into a FastAPI server deployed to AWS EC2 to simplify the image processing pipeline.

Previously, python-backend was built as individual AWS Lambda functions for serverless inference, using Terraform to provision resources (DynamoDB, S3, API Gateway, CloudWatch, Elastic Container Registry).

See branch [github-cd](https://github.com/skyfenton/waller/tree/github-cd) if interested in the latest state of the previous architecture.
