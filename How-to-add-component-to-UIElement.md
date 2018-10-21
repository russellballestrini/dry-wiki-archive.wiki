```
class UIComp : public Object
{
    URHO3D_OBJECT(UIComp, Object);

private:
    WeakPtr<UIElement> parent_;
    Vector2 size_;
    float speed_ = 100.f;
    
public:
    UIComp(Context* context, WeakPtr<UIElement> parent) : Object(context)
    {
        parent_ = parent;
        size_ = Vector2(parent_->GetSize());
        SubscribeToEvent(E_UPDATE, URHO3D_HANDLER(UIComp, HandleUpdate));
    }

    void HandleUpdate(StringHash eventType, VariantMap& eventData)
    {
        using namespace Update;
        float timeStep = eventData[P_TIMESTEP].GetFloat();

        if (size_.x_ > 400)
            speed_ = -100.f;
        else if (size_.x_ < 100)
            speed_ = 100.f;

        size_.x_ += speed_ * timeStep;
        size_.y_ += speed_ * timeStep;

        parent_->SetSize((int)size_.x_, (int)size_.y_);
    }
};
```
```

void Start()
{
    ...

    ui->GetRoot()->SetDefaultStyle(cache->GetResource<XMLFile>("UI/DefaultStyle.xml"));

    Button* b = ui->GetRoot()->CreateChild<Button>();
    b->SetPosition(300, 300);
    b->SetStyleAuto();
    b->SetSize(100, 100);

    SharedPtr<UIComp> uiLogic(new UIComp(context_, WeakPtr<UIElement>(b)));
    b->SetVar("AnyVarName", MakeCustomValue(uiLogic));
}
```