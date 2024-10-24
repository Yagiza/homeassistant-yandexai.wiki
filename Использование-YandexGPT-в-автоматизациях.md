С помощью `conversation.process` можно использовать YandexGPT в автоматизациях:

```yaml
automation:
  - alias: "Announce the current time every hour"
    trigger:
      - trigger: time_pattern
        hours: 1
    action:
      - action: conversation.process
        data:
          agent_id: conversation.yandexgpt
          text: "Сколько сейчас время?"
        response_variable: yagpt_response
      - service: tts.yandextts_say
        data:
          entity_id: media_player.music_player_daemon
          message: "{{ yagpt_response.response.speech.plain.speech | string }}"
```