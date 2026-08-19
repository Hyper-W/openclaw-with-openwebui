FROM alpine:latest


ENV TokenExportDir=/token
ENV TokenExportFile=token
ENV TokenExportPath=${TokenExportDir}/${TokenExportFile}

RUN apk add --no-cache openssl

VOLUME ["${TokenExportDir}"]

CMD ["sh", "-c", "openssl rand -hex 16 > ${TokenExportPath}"]