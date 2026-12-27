FROM alpine:3.25.1 AS builder

ENV APACHE_VERSION=httpd-2.4.72
ENV APACHE_APR_VERSION=apr-1.7.6
ENV APACHE_APR_UTIL_VERSION=apr-util-1.6.6
ENV APACHE_BUILD_PREFIX_BUILD=/web/build
ENV APACHE_PREFIX=/web/apache-2.4

RUN apk add --no-cache \
    build-base \
    pcre2-dev \
    openssl-dev \
    zlib-dev \
    expat-dev \
    curl \
    ca-certificates

RUN mkdir -p ${APACHE_BUILD_PREFIX_BUILD}

# SHA-256 of each tarball. Update these whenever a version above changes.
ENV APACHE_SHA256=4eafe4aeb1066a1b070c50752524be8ab2a4fad82958148035bc0d05fcce1eb9
ENV APACHE_APR_SHA256=6a10e7f7430510600af25fabf466e1df61aaae910bf1dc5d10c44a4433ccc81d
ENV APACHE_APR_UTIL_SHA256=acd5f38440eda830e40c4fe35c2a6b8119493cfdba9c9d73d985c317beb4e4f8

RUN cd ${APACHE_BUILD_PREFIX_BUILD} && \
    curl -fsSLO https://archive.apache.org/dist/httpd/${APACHE_VERSION}.tar.gz && \
    curl -fsSLO https://archive.apache.org/dist/apr/${APACHE_APR_VERSION}.tar.gz && \
    curl -fsSLO https://archive.apache.org/dist/apr/${APACHE_APR_UTIL_VERSION}.tar.gz && \
    echo "${APACHE_SHA256}  ${APACHE_VERSION}.tar.gz" | sha256sum -c - && \
    echo "${APACHE_APR_SHA256}  ${APACHE_APR_VERSION}.tar.gz" | sha256sum -c - && \
    echo "${APACHE_APR_UTIL_SHA256}  ${APACHE_APR_UTIL_VERSION}.tar.gz" | sha256sum -c - && \
    tar xzf ${APACHE_VERSION}.tar.gz && \
    tar xzf ${APACHE_APR_VERSION}.tar.gz && \
    tar xzf ${APACHE_APR_UTIL_VERSION}.tar.gz && \
    mv ${APACHE_APR_VERSION}      ${APACHE_VERSION}/srclib/apr && \
    mv ${APACHE_APR_UTIL_VERSION} ${APACHE_VERSION}/srclib/apr-util

RUN cd ${APACHE_BUILD_PREFIX_BUILD}/${APACHE_VERSION} && \
    ./configure --prefix=${APACHE_PREFIX} --enable-ssl --enable-so --with-included-apr && \
    make -j$(nproc) && \
    make install && \
    rm -rf ${APACHE_BUILD_PREFIX_BUILD}


FROM alpine:3.25.1

ENV APACHE_PREFIX=/web/apache-2.4
ENV INSTANCE_01=my-notes-web_p01

RUN apk add --no-cache \
    pcre2 \
    libssl3 \
    zlib \
    libexpat \
    curl \
    ca-certificates

RUN addgroup -S apache && adduser -S -D -H -G apache -s /sbin/nologin apache

COPY --from=builder --chown=apache:apache ${APACHE_PREFIX} ${APACHE_PREFIX}

USER apache

RUN mkdir -p \
    ${APACHE_PREFIX}/logs/${INSTANCE_01} \
    ${APACHE_PREFIX}/conf/${INSTANCE_01} \
    ${APACHE_PREFIX}/htdocs/localhost

COPY --chown=apache:apache ${INSTANCE_01}/ ${APACHE_PREFIX}/conf/${INSTANCE_01}/

EXPOSE 7377

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s \
    CMD curl -fk https://localhost:7377/ || exit 1

CMD ["sh", "-c", "exec ${APACHE_PREFIX}/bin/httpd -D FOREGROUND -f ${APACHE_PREFIX}/conf/${INSTANCE_01}/httpd.conf"]
