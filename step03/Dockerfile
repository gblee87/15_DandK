FROM  alpine:latest

# Image source labels, added by Datadog.
LABEL org.opencontainers.image.source="https://github.com/gblee87/15_dandk"
LABEL com.datadoghq.image.source_path="step03/Dockerfile"

RUN   apk update && apk add figlet
ADD   ./message /message
CMD   cat /message | figlet

