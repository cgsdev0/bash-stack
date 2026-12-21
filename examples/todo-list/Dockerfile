FROM ubuntu

ENV DEV false

RUN apt-get update && apt-get install ucspi-tcp

EXPOSE 3000

COPY . /app

WORKDIR /app
CMD [ "./start.sh" ]
