ARG OpenClawNodeVersion=lts

FROM node:${OpenClawNodeVersion}-alpine

ARG OpenClawVersion=latest

RUN npm install -g openclaw@${OpenClawVersion} \
    && npm cache clean --force

ENV PORT=18789

ENV OPENCLAW_GATEWAY_BIND=0.0.0.0

ENV TokenExportDir=/token
ENV TokenExportFile=token
ENV TokenExportPath=${TokenExportDir}/${TokenExportFile}

ENV OLLAMA_BASE_URL=http://ollama:11434
ENV OllamaModelName=gemma4
ENV OllamaModelParam=12b

ENV OPENCLAW_AUTO_APPROVE=true
ENV OpenClawGatewayControlUiAllowedOrigins=["http://localhost:11434"]


ENV McpSkillName="playwright"
ENV McpSkillUrl="http://playwright-mcp:3000/mcp"
ENV McpSkillTransport="streamable-http"

EXPOSE 18789

VOLUME ["${TokenExportDir}"]

CMD sh -c 'openclaw onboard --non-interactive --auth-choice ollama --custom-base-url "${OLLAMA_BASE_URL}" --custom-model-id "${OllamaModelName}:${OllamaModelParam}" --gateway-bind "lan" --gateway-auth "token" --gateway-token $(cat "${TokenExportPath}") --accept-risk --skip-health \
    && openclaw config set gateway.http.endpoints.chatCompletions.enabled true \
    && openclaw config set gateway.controlUi.allowedOrigins "${OpenClawGatewayControlUiAllowedOrigins}" \
    && openclaw mcp set "${McpSkillName}" "{\"url\":\"${McpSkillUrl}\",\"transport\":\"${McpSkillTransport}\"}" \
    && openclaw gateway run'