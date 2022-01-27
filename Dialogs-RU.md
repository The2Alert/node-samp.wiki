[Главная](Home-RU) **▸ Диалоги**

## Создание диалога

### 1 способ
Показ диалога, явно указав идентификатор:
```typescript
player.dialog({
    id: 0,
    caption: "Caption",
    info: "Info",
    buttons: ["Ok", "Cancel"],
    style: DialogStyles.MSGBOX
});
```

### 2 способ
Показ диалога, с заранее сгенерированным идентификатором:
```typescript
const dialog = new Dialog({
    caption: "Caption",
    info: "Info",
    buttons: ["Ok", "Cancel"],
    style: DialogStyles.MSGBOX
});

// <...>
player.dialog(dialog);
// <...>
```

## Создание обработчиков ответов

Прежде чем начинать создавать обработчики событий ответов с диалогов, необходимо инициализировать их работу:
```typescript
Dialog.response.init();
```

Создание обработчика:
```typescript
Dialog.response(dialog, (player, response) => {
    if(response.response)
        return;
    // <...>
});
```
