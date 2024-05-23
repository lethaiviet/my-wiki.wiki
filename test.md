    MockTurtle turtle;             // #2
    Handle* myValue = reinterpret_cast<Handle*>(GINT_TO_POINTER(1));
    EXPECT_CALL(turtle, MyFunction(_)) // #3
        .Times(AtLeast(1))
        .WillOnce(SetArgPointee<0>(myValue));