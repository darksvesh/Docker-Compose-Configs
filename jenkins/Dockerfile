# Используем официальный Jenkins LTS образ
FROM jenkins/jenkins:lts

# Работаем от root для установки пакетов
USER root

# Обновляем пакеты и устанавливаем необходимые инструменты
RUN apt-get update && apt-get install -y \
    ansible \
    git \
    curl \
    mc \
    openssh-client \
    sudo \
    python3-pip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Переключаемся обратно на пользователя Jenkins
USER jenkins

# Опционально: рабочая директория
WORKDIR /home/jenkins
