# FROM grafana/grafana:11.0.1
FROM iris-grafana-base:11.0.1

###### Customization ########################################
USER root

# Replace Favicon
COPY img/fav32.png /usr/share/grafana/public/img

# Replace Logo
COPY img/iris_icon.svg /usr/share/grafana/public/img/grafana_icon.svg

# Replace Email Template
COPY email/ng_alert_notification.html /usr/share/grafana/public/emails/ng_alert_notification.html

# Update Javascript
RUN find /usr/share/grafana/public/build/ -name '*.js' -exec sed -i 's|AppTitle="Grafana"|AppTitle="iris"|g' {} \; # Title shown in the browser tab

# Install libstdc++
RUN apk add --no-cache libstdc++  # Required for Remotesession with VSCode

# Switch back to the default non-root user
USER grafana
