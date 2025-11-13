FROM soldevelo/kafka:latest

ENV KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE=true
ENV KAFKA_CFG_NUM_PARTITIONS=3

EXPOSE 9092

# Команда запуска (по умолчанию уже задана в образе SolDevelo)
# ENTRYPOINT ["/opt/soldevelo/scripts/kafka/entrypoint.sh"]
# CMD ["kafka-server-start.sh", "/opt/soldevelo/kafka/config/server.properties"]
