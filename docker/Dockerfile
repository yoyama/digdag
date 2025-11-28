FROM azul/zulu-openjdk:11

ENV DEBIAN_FRONTEND noninteractive
ENV TERM dumb

WORKDIR /bootstrap
COPY bootstrap /bootstrap
RUN ./dependencies.sh

COPY entrypoint.sh /
ENTRYPOINT ["/entrypoint.sh"]
