# ContrasTED v1.0.0 (pinned commit; weights are not in the image, see README "Pretrained weights").
# The head and the S95 index are supplied as module inputs. ProstT5 is downloaded at run time from
# Hugging Face unless it is baked in (see the commented line below).
FROM python:3.11-slim

ARG CONTRASTED_COMMIT=7b0514826bb61dae98fe37b8b8e82bb14ad8d8d0

RUN apt-get update \
  && apt-get install -y --no-install-recommends git ca-certificates procps libatomic1 libgomp1 \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

# Foldseek 10.941cd33 (same version as the nf-core foldseek modules). Only the binary is copied, so it
# needs libatomic1 and libgomp1 from apt (above).
COPY --from=quay.io/biocontainers/foldseek:10.941cd33--h5021889_1 /usr/local/bin/foldseek /usr/local/bin/foldseek

RUN pip install --no-cache-dir uv

WORKDIR /opt/contrasted
RUN git clone https://github.com/dmmiller597/contrasted . \
  && git checkout ${CONTRASTED_COMMIT}

# Uses .python-version (3.11) and uv.lock
RUN uv sync --frozen

ENV PATH="/opt/contrasted/.venv/bin:$PATH"
ENV HF_HOME=/opt/huggingface
ENV CONTRASTED_DATA_DIR=/opt/contrasted/data

# Optional: bake ProstT5 weights into the image (large).
# RUN python -c "from transformers import T5EncoderModel, T5Tokenizer; T5Tokenizer.from_pretrained('Rostlab/ProstT5'); T5EncoderModel.from_pretrained('Rostlab/ProstT5')"

CMD ["/bin/bash"]
