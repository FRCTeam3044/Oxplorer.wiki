Wanting to command the robot to a specific position is very easy to do with Oxplorer. Here is an example command that will get the robot where it needs to go (DriveSubsystem here is a modified version of the REV SwerveMax drive subsystem, though you could swap it). It also uses  the example swerve following command shown [here](https://github.com/FRCTeam3044/Oxplorer/wiki/Path-Following#example-command-for-swerve), but this can be swapped too.

It also supports specifying waypoints, which you could use as a crude auto-builder. This functionality will be expanded on in future versions to allow for commands to be scheduled, interrupted, etc.

```java
public class GoToPoints extends Command {
    private final DriveSubsystem m_robotDrive;
    private final ArrayList<Pose2d> target;
    // You can add this to the constructor, it is left out for simplicity
    private final Supplier<Rotation2d> targetRotSupplier = () -> Rotation2d.fromDegrees(0);

    public static final PIDController kPathfindingXController = new PIDController(1, 0, 0);
    public static final PIDController kPathfindingYController = new PIDController(1, 0, 0);
    public static final ProfiledPIDController kPathfindingThetaController = new ProfiledPIDController(1, 0, 0,
            TrapezoidProfile.Constraints(PathfindingConstants.kMaxAngularSpeedRadiansPerSecond,
                    PathfindingConstants.kMaxAngularAccelerationRadiansPerSecondSquared));

    public GoToPoints(Pose2d target, DriveSubsystem m_robotDrive) {
        this.target = new ArrayList<Pose2d>();
        this.target.add(target);
        this.m_robotDrive = m_robotDrive;
        addRequirements(m_robotDrive);
    }

    public GoToPoints(ArrayList<Pose2d> target, DriveSubsystem m_robotDrive) {
        this.target = target;
        this.m_robotDrive = m_robotDrive;
        addRequirements(m_robotDrive);
    }

    @Override
    public void initialize() {
        try {
            TrajectoryConfig config = new TrajectoryConfig(PathfindingConstants.kMaxSpeedMetersPerSecond,
                    PathfindingConstants.kMaxAccelerationMetersPerSecondSquared);
            Trajectory myPath = m_robotDrive.pathfinder.generateTrajectory(m_robotDrive.getPose(), target, config);

            HolonomicDriveController controller = new HolonomicDriveController(kPathfindingXController,
                    kPathfindingYController, kPathfindingThetaController);

            FollowTrajectory followCommand = new FollowTrajectory(myPath, controller, targetRotSupplier, m_robotDrive,
                    m_robotDrive);
            followCommand.schedule();
        } catch (ImpossiblePathException e) {
            System.out.println("Impossible path, aborting");
        }
    }

    @Override
    public boolean isFinished() {
        return true;
    }
}
```