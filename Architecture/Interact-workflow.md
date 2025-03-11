# Interact workflow

In MuseScore 3, most of the interactions between the user and the model are done through commands.
There is a list of `shortcuts`, and `actions` are created from them (`QActions`). An action contains a command, and when the action is triggered, the command is first passed to the main window (`MuseScore`), where it may be processed. The command is then passed to the current view (`ScoreView`), where it may be processed. Finally, the command is passed to the model (`libmscore`), where the rest of the commands are processed.

[[mue_interaction_workflow_mu3.png|alt=mue_interaction_workflow_mu3]]

In MuseScore 4, the main window ([AppShell](AppShell)) defines only the UI structure of the application and does not contain any action handlers.
One new feature in MuseScore 4 is that there may be a model object (notation/libmscore) when the notation (score) view may not be loaded. For example, if we are currently working in the sequencer mode, then the notation (score) cannot process actions. Also, several handlers of the same action may appear in different places, which leads to complexity and code duplication.
For these reasons, a different workflow interaction is implemented in MuseScore 4.

[[mue_interaction_workflow_mu4.png|alt=mue_interaction_workflow_mu4]]

This architecture is very similar to [Flux architecture](https://facebook.github.io/flux/docs/in-depth-overview)

Example of sending and processing actions

Submit action

```cpp
void NotationToolBarModel::click(const QString& action)
{
    dispatcher()->dispatch(actions::namefromQString(action));
}
```

Register handlers

```cpp
NotationActionController::NotationActionController()
{
    dispatcher()->reg("note-input", this, &NotationActionController::toggleNoteInput);
    dispatcher()->reg("pad-note-4", [this]() { padNote(Pad::NOTE4); });
    ...
}

```

Handlers

```cpp
void NotationActionController::toggleNoteInput()
{
    auto notation = currentNotation();
    if (!notation) {
        return;
    }

    if (notation->inputState()->isNoteEnterMode()) {
        notation->endNoteEntry();
    } else {
        notation->startNoteEntry();
    }
}

void NotationActionController::padNote(const Pad& pad)
{
    auto notation = currentNotation();
    if (!notation) {
        return;
    }

    notation->padNote(pad);
}
```

Send notifications

```cpp
void Notation::startNoteEntry()
{
    ...
    m_inputStateChanged.notify();
}

void Notation::endNoteEntry()
{
    ...
    m_inputStateChanged.notify();
}

void Notation::padNote(const Pad& pad)
{
    ...
    m_inputStateChanged.notify();
}
```

Subscription and notification processing

```cpp
void NotationToolBarModel::onNotationChanged()
{
    std::shared_ptr<INotation> notation = globalContext()->currentNotation();

    //! NOTE Unsubscribe from previous notation, if it was
    m_notationChanged.resetOnNotify(this);
    m_inputStateChanged.resetOnNotify(this);

    if (notation) {
        m_inputStateChanged = notation->inputStateChanged();
        m_inputStateChanged.onNotify(this, [this]() {
            updateState();
        });
    }

    updateState();
}

void NotationPaintView::open()
{
    ...
    m_notation->inputStateChanged().onNotify(this, [this]() {
        onInputStateChanged();
    });
}

```
