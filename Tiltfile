load('ext://nerdctl', 'nerdctl_build')


nerdctl_build(
   ref='frontend',
   context='./frontend-app',
   dockerfile='./frontend-app/Dockerfile'
)

nerdctl_build(
   ref='backend',
   context='./backend-app',
   dockerfile='./backend-app/Dockerfile'
)



k8s_yaml(helm("./charts/frontend"))
k8s_yaml(helm("./charts/backend"))

k8s_resource("frontend", port_forwards=5173)
k8s_resource("backend", port_forwards=4000)