# Arquitectura de workflows

## Pipeline A — Texto/imagem para vídeo
Entrada: prompt + imagem de referência opcional.
1. Load prompt/reference.
2. Load model and text encoder required by the selected workflow.
3. Encode text/image conditioning.
4. Sample video latent.
5. Decode frames.
6. Save video.
7. Review and approve.

## Pipeline B — Wan
Use um workflow Wan 2.2 oficial/actualizado e compatível com a versão do ComfyUI. Confirmar:
- variante do modelo e respectivos pesos;
- nodes requeridos;
- resolução, frames e duração suportados;
- requisitos de VRAM e memória;
- licença dos pesos.

Repositório: https://github.com/Wan-Video/Wan2.2

## Pipeline C — LTX
Para novos projectos, consultar o repositório LTX actual e a documentação correspondente. O repositório LTX-Video antigo foi substituído para desenvolvimento novo pelo LTX-2.5.
- Confirmar a licença de código e a licença separada dos pesos.
- Confirmar workflow ComfyUI compatível.
- Não misturar nodes/modelos de versões diferentes.

Repositório: https://github.com/Lightricks/LTX-2
Documentação: https://docs.ltx.io/

## Pipeline D — montagem
1. Seleccionar os clips aprovados.
2. Organizar a sequência e manter continuidade.
3. Inserir música/voz autorizada.
4. Sincronizar cortes com batidas e frases.
5. Inserir legendas revistas.
6. Misturar áudio e normalizar níveis.
7. Exportar H.264 MP4, proporção e resolução pedidas.
8. Rever o ficheiro final num telemóvel.

## Não incluído
Os ficheiros são uma arquitectura e instruções. Não contêm workflows JSON testados, pesos de modelos ou credenciais. Os workflows concretos devem ser descarregados da biblioteca oficial do ComfyUI ou do repositório do modelo e validados no ambiente escolhido.
