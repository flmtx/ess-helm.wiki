Each optional additional values file used needs to be prefixed with -f 

Use this upgrade syntax to require email + token to register for umchat

1. Make sure KUBECONFIG K3s.yaml at /etc/rancher/k3s/k3s.yaml is pointing to server ip address in this case 192.168.1.200

2. add this to /home/maddog/ess-config-values/matrix-authentication-service-additional-in-helm.yaml

matrixAuthenticationService:
  additional:
    user-config.yaml:
      config: |
        email:
          from: '"Pluginip" <noreply@pluginip.com>'
          reply_to: '"Pluginip" <noreply@pluginip.com>'
          transport: smtp
          mode: starttls
          hostname: "smtp.gmail.com"
          port: 587
          username: pluginipinbox@gmail.com
          password: tkrd zeix hnsc jdgg
        account:
          password_registration_enabled: true
          password_recovery_enabled: true
          account_deactivation_allowed: true
          login_with_email_allowed: true
        rate_limiting:
          account_recovery:
            per_ip:
              burst: 3
              per_second: 0.0008
            per_address:
              burst: 3
              per_second: 0.0002
          login:
            per_ip:
              burst: 3
              per_second: 0.05
            per_account:
              burst: 1800
              per_second: 0.5
          registration:
            burst: 3
            per_second: 0.0008

3. run this command to add fragment:
helm upgrade --install --namespace "ess" ess oci://ghcr.io/element-hq/ess-helm/matrix-stack -f ~/ess-config-values/hostnames.yaml -f ~/ess-config-values/matrix-authentication-service-additional-in-helm.yaml -f ~/ess-config-values/tls.yaml --wait

See "Tech — The Lazy Automator: The Simplest Way to Learn Kubernetes — Step‐by‐Step with Portainer How to add the Portainer GUI to Kubernetes and use it" wiki page to see how to access the Portainer GUI at 192.168.1.200:30777 on the K3s umchat cluster.

