FROM opensuse/tumbleweed:latest AS chef
WORKDIR /app

RUN zypper --non-interactive refresh && \
    zypper --non-interactive install --no-recommends \
        rust \
        cargo \
        gcc-c++ \
        clang \
        mold \
        cmake \
        pkg-config \
        dlib-devel \
        openblas-devel && \
    zypper clean --all

# Configure Rust to use mold via clang as the linker driver
ENV RUSTFLAGS="-C linker=clang -C link-arg=-fuse-ld=mold"

# Install cargo-chef
RUN cargo install --locked cargo-chef

# 2. Planner: compute the dependency recipe
FROM chef AS planner
COPY . .
RUN cargo chef prepare --bin dfr_starter_template --recipe-path recipe.json

FROM chef AS builder
COPY --from=planner /app/recipe.json recipe.json
RUN cargo chef cook --release --recipe-path recipe.json

COPY . .
RUN cargo build --release --bin dfr_starter_template

FROM alpine:3.23.2 AS unzipper
WORKDIR /downloaded_files
RUN apk add bzip2 wget curl

RUN wget -P /opt/ https://github.com/davisking/dlib-models/raw/master/dlib_face_recognition_resnet_model_v1.dat.bz2 \
    https://github.com/davisking/dlib-models/raw/master/mmod_human_face_detector.dat.bz2 \
    https://github.com/davisking/dlib-models/raw/master/shape_predictor_68_face_landmarks_GTX.dat.bz2

RUN bzip2 -d /opt/dlib_face_recognition_resnet_model_v1.dat.bz2 \
    /opt/mmod_human_face_detector.dat.bz2 \
    /opt/shape_predictor_68_face_landmarks_GTX.dat.bz2

FROM opensuse/tumbleweed:latest AS runtime
WORKDIR /app

RUN zypper --non-interactive refresh && \
    zypper --non-interactive install --no-recommends \
        "libdlib20_*" \
        "libopenblas_*" \
        ca-certificates && \
    zypper clean --all

COPY --from=builder /app/target/release/dfr_starter_template /usr/local/bin
COPY --from=unzipper /opt/ /app/models/
COPY ./assets /app/assets
ENTRYPOINT ["/usr/local/bin/dfr_starter_template"]
