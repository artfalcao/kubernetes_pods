# Steps to follow
    1. docker build -t arthur/simple_app:latest --quiet .
    2. docker images
    3. kubectl version --client
    4. kubectl cluster-info
    5. kubectl apply -f pod.yml --dry-run=client (verify manifest content to make sure there aren't any errors)
    6. kubectl apply -f pod.yml --dry-run=server (ensure compatibity with cluster-side admission controllers or policies)
    # kubectl appy -> create or update the targeted resource
    7. kubectl create -f pod.yml --dry-run=server