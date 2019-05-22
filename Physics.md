# Overview
Doing physics is pretty simple. The basic steps are:
1. Add PhysicsWorld
2. Add RigidBody and CollisionShape to each physical node
3. Change parameters (weight, linear/angular velocity)

# Creating PhysicsWorld
First we create a `PhysicsWorld` Component and attach it to the Scene

`PhysicsWorld* PhysWorld = GetScene()->CreateComponent<PhysicsWorld>();`

That's it. It'll have default gravity (9.81m/s<sup>2</sup>). To change it (simulating gravity on other planets, etc.) do:
`PhysWorld->SetGravity(Vector3(0.f, GravitySpeed, 0.f));`

where gravity speed is a negative float (or positive if pointing up)

# Adding RigidBody and CollisionShape to nodes
Each node, in order to be affected by `PhysicsWorld`, should have a `RigidBody` (with optional mass) to simulate gravity and a `CollisionShape` to collide with other `CollisionShape` components.

	Node* Box = MainScene->CreateChild("PhysicalBox");
	Box->SetPosition(Position); // Set spawn location
	Box->SetRotation(Rotation); // Set direction

	RigidBody* BoxBody = Box->CreateComponent<RigidBody>();
	BoxBody->SetMass(0.5);

	ResourceCache* Cache = MainScene->GetSubsystem<ResourceCache>();
	StaticModel* BoxModel = Box->CreateComponent<StaticModel>();
	BoxModel->SetModel(Cache->GetResource<Model>("Models/Box.mdl"));

	CollisionShape* BoxCollision= Box->CreateComponent<CollisionShape>();
	BoxCollision->SetShapeType(ShapeType::SHAPE_BOX);
	BoxCollision->SetBox(Vector3::ONE);

We created a node, added the component and set the up. The `SetMass()` takes a float as mass in kilograms. In this example, the mass of the box is 500 grams, which is pretty light. Heavier masses need bigger forces to move them. Setting a mass of 0 means no weight, and the Node becomes static.

# Launching things
Making things fly is also easy, but basic vector math is needed to get it working. Changing the order of multiplication here would break the function!

	void LaunchNode(Node* PhysNode) {
		float LanchPower = 10.0f;
		RigidBody* NodeBody = PhysNode->GetComponent<RigidBody>();
		if(NodeBody != nullptr)
			Ball->SetLinearVelocity(PhysNode->GetRotation() * Vector3(0.0f, 0.25f, 1.0f) * LaunchPower);
	}

The vector constant here is a vector pointing forward with a slight upwards direction, rotated to point in same direction as the node, and amplified.