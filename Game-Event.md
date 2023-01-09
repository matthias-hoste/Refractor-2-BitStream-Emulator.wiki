	GameEvent{
		7bits eventId;
		//extra data that is read by the GameEvent::deSerialize method
	}

Game events are registered on game startup, after registering they are assigned an id(eventId) which is sent in packets