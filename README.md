# Smart Library | Unit 3 practice
Adapted from the provided training manual. Local lab only. The API keeps records in process memory. Restarts erase changes and replicas do not share loans. Use a shared persistent database for real use.

## Run from the extracted project folder in Ubuntu
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    python -m pytest -v --cov=app --junitxml=reports/test-results.xml tests/
    python run.py

Visit http://localhost:5000/api/health and http://localhost:5000/api/books. Use POST /api/borrow and POST /api/return with {"user_id":"U101","book_id":"B001"} in JSON. Stop Flask before mapping Docker port 5000.

## Local deployment
    docker build -t library-management-platform:v1.0.0 .
    docker run -d -p 127.0.0.1:5000:5000 --name library-container library-management-platform:v1.0.0
    minikube start --driver=docker
    minikube image load library-management-platform:v1.0.0
    minikube kubectl -- apply -f k8s/
    minikube kubectl -- rollout status deployment/library-deployment
    minikube kubectl -- get pods
    minikube kubectl -- port-forward service/library-service 5001:5000

Check http://localhost:5001/api/health while forwarding. Run the Jenkins pipeline from SCM on a trusted local lab account with Docker and Minikube available. The job polls every five minutes after the first build. Each build loads its own tag into Minikube.

## Student assignment
Use a separate repository. Implement students, faculty, courses, enrollments and grades. Test the 18-credit semester limit, enrollment conflicts and GPA. Update image references throughout, including Jenkins, and use NodePort 30090. Save PRs, test results, container status, three ready pods and replacement evidence for the report.

## CI/CD Automation

Jenkins automatically tests, builds and deploys the application to Kubernetes after changes to the main branch.
