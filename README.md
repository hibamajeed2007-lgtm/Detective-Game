"# Detective-Game" 

/*
 * ===================================================================
 *  DETECTIVE CRIME INVESTIGATION GAME  -  "Case Files: The Hidden Truth"
 *  Java OOP project (single file, Swing - nothing to install)
 * ===================================================================
 *  HOW TO RUN:  open this folder in VS Code and press the Run button
 *               above "public static void main" (class DetectiveGame).
 *               Keep the "assets" folder next to this file.
 *
 *  The 4 pillars of OOP:
 *   1. ENCAPSULATION - private fields + getters/setters (Evidence, Suspect, InvestigationState...)
 *   2. INHERITANCE   - GameCharacter <- Suspect / Detective ; Evidence <- PhysicalEvidence,
 *                      DocumentEvidence, ...
 *   3. POLYMORPHISM  - Evidence.analyze() and GameCharacter.interact() behave differently per subclass
 *   4. ABSTRACTION   - abstract classes Evidence / GameCharacter, interface ScreenController
 *  Exception handling: GameException and its subclasses (CaseLockedException, InvalidEvidenceException,
 *                      InvalidSuspectException, CorruptedSaveException ...), ResourceLoadException.
 *  File handling:      data/*.txt (profiles, progress, settings, leaderboard), data/logs/game.log,
 *                      assets/case-data/*.txt (the case files).
 * ===================================================================
 */

import java.awt.BasicStroke;
import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Component;
import java.awt.Cursor;
import java.awt.Dimension;
import java.awt.FlowLayout;
import java.awt.Font;
import java.awt.FontMetrics;
import java.awt.GradientPaint;
import java.awt.Graphics2D;
import java.awt.Graphics;
import java.awt.GraphicsDevice;
import java.awt.GraphicsEnvironment;
import java.awt.GridBagConstraints;
import java.awt.GridBagLayout;
import java.awt.Insets;
import java.awt.KeyboardFocusManager;
import java.awt.LayoutManager;
import java.awt.RadialGradientPaint;
import java.awt.Rectangle;
import java.awt.RenderingHints;
import java.awt.Shape;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.ComponentAdapter;
import java.awt.event.ComponentEvent;
import java.awt.event.KeyEvent;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.awt.event.WindowAdapter;
import java.awt.event.WindowEvent;
import java.awt.geom.Ellipse2D;
import java.awt.geom.PathIterator;
import java.awt.geom.Point2D;
import java.awt.geom.QuadCurve2D;
import java.awt.geom.RoundRectangle2D;
import java.awt.image.BufferedImage;
import java.io.BufferedInputStream;
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.nio.file.AtomicMoveNotSupportedException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.Comparator;
import java.util.EnumMap;
import java.util.EnumSet;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Optional;
import java.util.Set;
import java.util.WeakHashMap;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;
import java.util.function.LongConsumer;
import java.util.logging.ConsoleHandler;
import java.util.logging.FileHandler;
import java.util.logging.Level;
import java.util.logging.Logger;
import java.util.logging.SimpleFormatter;
import java.util.regex.Pattern;
import java.util.zip.CRC32;
import javax.imageio.ImageIO;
import javax.sound.sampled.AudioFormat;
import javax.sound.sampled.AudioInputStream;
import javax.sound.sampled.AudioSystem;
import javax.sound.sampled.Clip;
import javax.sound.sampled.FloatControl;
import javax.sound.sampled.LineEvent;
import javax.swing.AbstractButton;
import javax.swing.BorderFactory;
import javax.swing.Box;
import javax.swing.BoxLayout;
import javax.swing.ButtonGroup;
import javax.swing.DefaultListCellRenderer;
import javax.swing.DefaultListModel;
import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JComboBox;
import javax.swing.JComponent;
import javax.swing.JDialog;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JLayeredPane;
import javax.swing.JList;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.JRadioButton;
import javax.swing.JScrollPane;
import javax.swing.JSlider;
import javax.swing.JTable;
import javax.swing.JTextField;
import javax.swing.KeyStroke;
import javax.swing.ListSelectionModel;
import javax.swing.ScrollPaneConstants;
import javax.swing.SwingConstants;
import javax.swing.SwingUtilities;
import javax.swing.Timer;
import javax.swing.plaf.basic.BasicButtonUI;
import javax.swing.table.AbstractTableModel;
import javax.swing.table.DefaultTableCellRenderer;
import javax.swing.table.JTableHeader;
import javax.swing.text.View;

/**
 * DetectiveGame - the application class of "Detective Crime Investigation Game - Case Files: The
 * Hidden Truth". The game window is built with Swing, which is part of every standard JDK, so
 * nothing besides Java itself has to be installed.
 *
 * <p>Start-up sequence:</p>
 * <ol>
 *     <li>configure logging (data/logs/game.log);</li>
 *     <li>create the {@link GameContext}: data folder, data files, case files, profiles;</li>
 *     <li>create the window (default 1440 x 900, minimum 1100 x 700);</li>
 *     <li>start the audio and apply the saved settings;</li>
 *     <li>show the splash screen.</li>
 * </ol>
 * <p>If the data cannot be prepared (for example the folder is read-only) the player gets a clear
 * message and the application closes instead of crashing.</p>
 */
public class DetectiveGame {

    private static final Logger LOG = GameLogger.get(DetectiveGame.class);

    public static final int DEFAULT_WIDTH = 1440;
    public static final int DEFAULT_HEIGHT = 900;
    public static final int MIN_WIDTH = 800;
    public static final int MIN_HEIGHT = 520;

    private DetectiveGame() {
    }

    /** Starts the game on the Swing event thread. */
    public static void main(String[] args) {
        SwingUtilities.invokeLater(DetectiveGame::start);
    }

    private static void start() {
        DataPaths paths = DataPaths.fromDefaultLocation();
        GameLogger.configure(paths.logFile());
        LOG.info("Starting Detective Crime Investigation Game. Data folder: " + paths.root());

        GameContext context;
        try {
            context = GameContext.initialise(paths);
        } catch (IOException | ResourceLoadException e) {
            LOG.log(Level.SEVERE, "Start-up failed", e);
            JOptionPane.showMessageDialog(null,
                    "The game could not prepare its data files.\n\n" + e.getMessage()
                            + "\n\nCheck that the folder " + paths.root() + " is writable.",
                    "Unable to start", JOptionPane.ERROR_MESSAGE);
            System.exit(1);
            return;
        }

        GameSettings settings = context.getSettings();
        Palette.apply(settings.getTheme());

        // Fit the default size on smaller screens.
        Rectangle screen = GraphicsEnvironment.getLocalGraphicsEnvironment().getMaximumWindowBounds();
        int width = (int) Math.min(DEFAULT_WIDTH, screen.getWidth() * 0.97);
        int height = (int) Math.min(DEFAULT_HEIGHT, screen.getHeight() * 0.95);

        JFrame frame = new JFrame("Detective Crime Investigation Game - Case Files: The Hidden Truth");
        frame.setDefaultCloseOperation(JFrame.DO_NOTHING_ON_CLOSE);
        frame.setMinimumSize(new Dimension((int) Math.min(MIN_WIDTH, screen.getWidth()),
                (int) Math.min(MIN_HEIGHT, screen.getHeight())));
        java.awt.Image icon = Navigator.appIcon();
        if (icon != null) {
            frame.setIconImage(icon);
        }
        Navigator.init(frame, width, height);
        frame.addWindowListener(new WindowAdapter() {
            @Override
            public void windowClosing(WindowEvent e) {
                shutdown();
                frame.dispose();
                System.exit(0);
            }
        });

        AudioManager.get().init(settings.getMusicVolume(), settings.getSfxVolume());
        Navigator.applySettings(settings);

        Navigator.goTo(Screen.SPLASH);
        frame.setExtendedState(JFrame.MAXIMIZED_BOTH);   // always fits the screen
        frame.setVisible(true);
    }

    /** Saves the running investigation and releases audio resources. */
    public static void shutdown() {
        try {
            GameContext.get().saveCurrentGame();
        } catch (IOException | IllegalStateException e) {
            LOG.log(Level.WARNING, "Could not save on exit", e);
        }
        AudioManager.get().shutdown();
        LOG.info("Game closed.");
    }
}

// ======================================================================
// exception/CaseLockedException.java
// ======================================================================
/**
 * CaseLockedException - thrown when the player tries to open a case that has not been unlocked
 * yet (Case 02 needs Case 01 solved, Case 03 needs Case 02 solved).
 */
class CaseLockedException extends GameException {

    private final String caseId;

    public CaseLockedException(String caseId, String caseTitle) {
        super("\"" + caseTitle + "\" is still locked. Solve the previous case to open this file.",
                "Attempt to open locked case " + caseId);
        this.caseId = caseId;
    }

    public String getCaseId() {
        return caseId;
    }
}

// ======================================================================
// exception/CorruptedSaveException.java
// ======================================================================
/**
 * CorruptedSaveException - thrown when progress.txt (or another data file) contains data that
 * cannot be parsed or fails its checksum. The repository backs the damaged file up before
 * reporting this error so the player never loses the original file silently.
 */
class CorruptedSaveException extends GameException {

    public CorruptedSaveException(String technicalMessage, Throwable cause) {
        super("Your saved game appears to be damaged and cannot be loaded. "
                + "A backup copy was kept in the data folder.", technicalMessage, cause);
    }
}

// ======================================================================
// exception/DuplicateEvidenceException.java
// ======================================================================
/**
 * DuplicateEvidenceException - thrown when the player tries to add an item to the inventory
 * that is already there. Extends {@link InvalidEvidenceException} because it is a special case
 * of an invalid evidence operation.
 */
class DuplicateEvidenceException extends InvalidEvidenceException {

    public DuplicateEvidenceException(String evidenceName) {
        super(evidenceName + " is already in your inventory.", "Duplicate evidence: " + evidenceName);
    }
}

// ======================================================================
// exception/GameException.java
// ======================================================================
/**
 * GameException - base class of all game-specific (checked) exceptions.
 *
 * <p>Every game exception carries a <b>user message</b>: a short, friendly sentence that the
 * controllers show in a dialog. The technical message (from {@link #getMessage()}) is
 * written to the log file instead. This keeps error dialogs understandable while still keeping
 * the details needed for debugging.</p>
 *
 * <p><b>Inheritance:</b> all custom exceptions below extend this class, so a controller can
 * catch {@code GameException} once and handle every game rule violation the same way.</p>
 */
class GameException extends Exception {

    private final String userMessage;

    public GameException(String userMessage) {
        super(userMessage);
        this.userMessage = userMessage;
    }

    public GameException(String userMessage, String technicalMessage) {
        super(technicalMessage);
        this.userMessage = userMessage;
    }

    public GameException(String userMessage, String technicalMessage, Throwable cause) {
        super(technicalMessage, cause);
        this.userMessage = userMessage;
    }

    /** @return the friendly message shown to the player */
    public String getUserMessage() {
        return userMessage;
    }
}

// ======================================================================
// exception/InvalidCaseException.java
// ======================================================================
/**
 * InvalidCaseException - thrown when a case id does not exist (for example an id read from a
 * damaged save file).
 */
class InvalidCaseException extends GameException {

    public InvalidCaseException(String caseId) {
        super("The requested case file could not be found.", "Unknown case id: " + caseId);
    }
}

// ======================================================================
// exception/InvalidEvidenceException.java
// ======================================================================
/**
 * InvalidEvidenceException - thrown when an evidence id does not belong to the current case,
 * when evidence that has not been collected is used, or when too little evidence is presented
 * with a verdict.
 */
class InvalidEvidenceException extends GameException {

    public InvalidEvidenceException(String userMessage, String technicalMessage) {
        super(userMessage, technicalMessage);
    }
}

// ======================================================================
// exception/InvalidSuspectException.java
// ======================================================================
/**
 * InvalidSuspectException - thrown when no suspect, or a suspect that does not belong to the
 * case, is selected for interrogation or for the final verdict.
 */
class InvalidSuspectException extends GameException {

    public InvalidSuspectException(String userMessage, String technicalMessage) {
        super(userMessage, technicalMessage);
    }
}

// ======================================================================
// exception/ResourceLoadException.java
// ======================================================================
/**
 * ResourceLoadException - unchecked exception for missing packaged resources that the game
 * cannot run without (an FXML screen or a case data file). Optional resources such as images
 * and sounds never throw this; they fall back to a placeholder instead.
 */
class ResourceLoadException extends RuntimeException {

    public ResourceLoadException(String message, Throwable cause) {
        super(message, cause);
    }

    public ResourceLoadException(String message) {
        super(message);
    }
}

// ======================================================================
// model/Achievement.java
// ======================================================================
/**
 * Achievement - badges a detective can earn. They are stored in players.txt by enum name
 * and displayed on the result screen and in the case files.
 */
enum Achievement {
    FIRST_CASE("Case Closed", "Solve your first case."),
    SHARP_EYE("Sharp Eye", "Collect every piece of evidence in a case."),
    MASTER_LOGICIAN("Master Logician", "Discover every valid clue connection in a case."),
    FLAWLESS("Flawless", "Solve a case on the first accusation without using hints."),
    SWIFT_JUSTICE("Swift Justice", "Solve a case in under half of its par time."),
    CHIEF_INSPECTOR("Chief Inspector", "Solve all three cases.");

    private final String title;
    private final String description;

    Achievement(String title, String description) {
        this.title = title;
        this.description = description;
    }

    public String getTitle() {
        return title;
    }

    public String getDescription() {
        return description;
    }

    /**
     * Safe conversion used while reading files: unknown names return {@code null}
     * instead of throwing, so an outdated players.txt never crashes the game.
     *
     * @param name enum constant name
     * @return the achievement or {@code null}
     */
    public static Achievement fromNameOrNull(String name) {
        for (Achievement achievement : values()) {
            if (achievement.name().equalsIgnoreCase(name.trim())) {
                return achievement;
            }
        }
        return null;
    }
}

// ======================================================================
// model/CCTVFootage.java
// ======================================================================
/**
 * CCTVFootage - a recording from a security camera.
 *
 * <p><b>Polymorphism:</b> analysis enhances the video frames and reads the timestamps. The
 * type-specific {@code detail} field holds the camera name and the recording window.</p>
 */
class CCTVFootage extends Evidence {

    CCTVFootage(Builder builder) {
        super(builder);
    }

    @Override
    public EvidenceType getType() {
        return EvidenceType.CCTV;
    }

    @Override
    public String analyze() {
        return "CCTV FRAME ENHANCEMENT\n"
                + "Camera: " + getDetail() + "\n"
                + "Procedure: frame-by-frame review, contrast enhancement, timestamp check.\n\n"
                + "OBSERVATION: " + getFinding();
    }

    @Override
    public String getDescription() {
        return "Security footage. " + super.getDescription();
    }
}

// ======================================================================
// model/CaseProgress.java
// ======================================================================
/**
 * CaseProgress - the status of one case for one player (locked / unlocked / solved) and the
 * best score achieved.
 *
 * <p><b>cases.txt record format</b> (one line per player and case):</p>
 * <pre>playerName|caseId|caseTitle|STATUS|bestScore|timesSolved</pre>
 */
class CaseProgress implements Saveable {

    private final String playerName;
    private final String caseId;
    private final String caseTitle;
    private CaseStatus status;
    private int bestScore;
    private int timesSolved;

    public CaseProgress(String playerName, String caseId, String caseTitle,
                        CaseStatus status, int bestScore, int timesSolved) {
        if (playerName == null || playerName.isBlank() || caseId == null || caseId.isBlank()) {
            throw new IllegalArgumentException("Case progress requires a player and a case id");
        }
        if (bestScore < 0 || timesSolved < 0) {
            throw new IllegalArgumentException("Scores and counters cannot be negative");
        }
        this.playerName = playerName;
        this.caseId = caseId;
        this.caseTitle = caseTitle == null ? "" : caseTitle;
        this.status = status == null ? CaseStatus.LOCKED : status;
        this.bestScore = bestScore;
        this.timesSolved = timesSolved;
    }

    public String getPlayerName() {
        return playerName;
    }

    public String getCaseId() {
        return caseId;
    }

    public String getCaseTitle() {
        return caseTitle;
    }

    public CaseStatus getStatus() {
        return status;
    }

    /**
     * Unlocks the case. A solved case stays solved.
     */
    public void unlock() {
        if (status == CaseStatus.LOCKED) {
            status = CaseStatus.UNLOCKED;
        }
    }

    /**
     * Records a successful solve and keeps the best score.
     *
     * @param score the final score of this solve
     * @return {@code true} if this is the first time the case was solved
     */
    public boolean recordSolve(int score) {
        boolean first = status != CaseStatus.SOLVED;
        status = CaseStatus.SOLVED;
        timesSolved++;
        bestScore = Math.max(bestScore, Math.max(0, score));
        return first;
    }

    public int getBestScore() {
        return bestScore;
    }

    public int getTimesSolved() {
        return timesSolved;
    }

    @Override
    public List<String> toRecordLines() {
        return List.of(playerName + "|" + caseId + "|" + caseTitle.replace("|", "/") + "|"
                + status.name() + "|" + bestScore + "|" + timesSolved);
    }
}

// ======================================================================
// model/CaseStatus.java
// ======================================================================
/**
 * CaseStatus - progression state of a case for one player.
 */
enum CaseStatus {
    LOCKED("Locked"),
    UNLOCKED("Unlocked"),
    SOLVED("Solved");

    private final String label;

    CaseStatus(String label) {
        this.label = label;
    }

    public String getLabel() {
        return label;
    }

    /** @return {@code true} if the case may be played */
    public boolean isPlayable() {
        return this != LOCKED;
    }
}

// ======================================================================
// model/ClueConnection.java
// ======================================================================
/**
 * ClueConnection - a valid link between two items on the evidence board.
 *
 * <p>An endpoint is either an evidence id (e.g. "E02") or a suspect id (e.g. "S1"). The
 * connection is order-independent: linking A to B is the same as linking B to A.</p>
 */
class ClueConnection {

    private final String endpointA;
    private final String endpointB;
    private final String deduction;

    public ClueConnection(String endpointA, String endpointB, String deduction) {
        if (endpointA == null || endpointB == null || endpointA.isBlank() || endpointB.isBlank()) {
            throw new IllegalArgumentException("A connection needs two endpoints");
        }
        if (endpointA.trim().equals(endpointB.trim())) {
            throw new IllegalArgumentException("A connection cannot link an item to itself");
        }
        this.endpointA = endpointA.trim();
        this.endpointB = endpointB.trim();
        this.deduction = deduction == null ? "" : deduction;
    }

    /**
     * Builds the normalised key of a pair (alphabetical order) - used for saving and lookup.
     */
    public static String keyOf(String a, String b) {
        String first = a.trim();
        String second = b.trim();
        return first.compareTo(second) <= 0 ? first + "|" + second : second + "|" + first;
    }

    public String getKey() {
        return keyOf(endpointA, endpointB);
    }

    /** @return {@code true} if this connection links the two given items, in any order */
    public boolean matches(String a, String b) {
        return getKey().equals(keyOf(a, b));
    }

    public String getEndpointA() {
        return endpointA;
    }

    public String getEndpointB() {
        return endpointB;
    }

    public String getDeduction() {
        return deduction;
    }
}

// ======================================================================
// model/ConnectionResult.java
// ======================================================================
/**
 * ConnectionResult - feedback produced when the player links two items on the evidence board.
 */
class ConnectionResult {

    /** What happened when the two items were linked. */
    public enum Outcome { CORRECT, INCORRECT, ALREADY_FOUND }

    private final Outcome outcome;
    private final String itemA;
    private final String itemB;
    private final String message;

    public ConnectionResult(Outcome outcome, String itemA, String itemB, String message) {
        this.outcome = outcome;
        this.itemA = itemA;
        this.itemB = itemB;
        this.message = message;
    }

    public Outcome getOutcome() { return outcome; }
    public String getItemA() { return itemA; }
    public String getItemB() { return itemB; }
    public String getMessage() { return message; }

    public boolean isCorrect() {
        return outcome == Outcome.CORRECT;
    }
}

// ======================================================================
// model/CrimeCase.java
// ======================================================================
/**
 * CrimeCase - a complete mystery: story, suspects, evidence, valid clue connections and the
 * solution.
 *
 * <p>Cases are not hard-coded in Java. They are read from text files in
 * {@code resources/case-data/} by {@link CaseDataLoader}; this class
 * only stores the loaded data and offers look-up methods.</p>
 *
 * <p><b>Encapsulation:</b> the culprit id and the proving evidence are private. Outside code
 * can ask {@link #isCulprit(String)} or {@link #isProvingEvidence(String)} but cannot change
 * the solution.</p>
 */
class CrimeCase {

    private final String id;
    private final int number;
    private final String title;
    private final Difficulty difficulty;
    private final String location;
    private final String sceneName;
    private final String victim;
    private final String summary;
    private final String briefing;
    private final String coverImage;
    private final String sceneImage;
    private final List<String> objectives;
    private final List<Suspect> suspects = new ArrayList<>();
    private final List<Evidence> evidence = new ArrayList<>();
    private final List<ClueConnection> connections = new ArrayList<>();
    private final List<String> timeline = new ArrayList<>();

    private String culpritId;
    private final Set<String> provingEvidence = new LinkedHashSet<>();
    private String motive = "";
    private String explanation = "";
    private String endingPerfect = "";
    private String endingStandard = "";
    private String endingFailed = "";

    public CrimeCase(String id, int number, String title, Difficulty difficulty, String location,
                     String sceneName, String victim, String summary, String briefing,
                     String coverImage, String sceneImage, List<String> objectives) {
        if (id == null || id.isBlank() || title == null || title.isBlank() || difficulty == null) {
            throw new IllegalArgumentException("A case requires an id, a title and a difficulty");
        }
        this.id = id.trim();
        this.number = number;
        this.title = title.trim();
        this.difficulty = difficulty;
        this.location = location;
        this.sceneName = sceneName;
        this.victim = victim;
        this.summary = summary;
        this.briefing = briefing;
        this.coverImage = coverImage;
        this.sceneImage = sceneImage;
        this.objectives = objectives == null ? List.of() : List.copyOf(objectives);
    }

    // ---------------------------------------------------------------- building (used by loader)

    public void addSuspect(Suspect suspect) {
        if (findSuspect(suspect.getId()).isPresent()) {
            throw new IllegalArgumentException("Duplicate suspect id " + suspect.getId() + " in " + id);
        }
        suspects.add(suspect);
    }

    public void addEvidence(Evidence item) {
        if (findEvidence(item.getId()).isPresent()) {
            throw new IllegalArgumentException("Duplicate evidence id " + item.getId() + " in " + id);
        }
        evidence.add(item);
    }

    public void addConnection(ClueConnection connection) {
        connections.add(connection);
    }

    public void addTimelineEntry(String entry) {
        timeline.add(entry);
    }

    /**
     * Stores the solution of the case.
     *
     * @param culpritId        id of the guilty suspect
     * @param provingEvidence  evidence ids that prove the culprit's guilt
     */
    public void setSolution(String culpritId, Set<String> provingEvidence, String motive, String explanation,
                            String endingPerfect, String endingStandard, String endingFailed) {
        this.culpritId = culpritId;
        this.provingEvidence.clear();
        this.provingEvidence.addAll(provingEvidence);
        this.motive = motive;
        this.explanation = explanation;
        this.endingPerfect = endingPerfect;
        this.endingStandard = endingStandard;
        this.endingFailed = endingFailed;
    }

    // ---------------------------------------------------------------- look-ups

    public Optional<Evidence> findEvidence(String evidenceId) {
        return evidence.stream().filter(e -> e.getId().equals(evidenceId)).findFirst();
    }

    public Optional<Suspect> findSuspect(String suspectId) {
        return suspects.stream().filter(s -> s.getId().equals(suspectId)).findFirst();
    }

    public Optional<ClueConnection> findConnection(String a, String b) {
        return connections.stream().filter(c -> c.matches(a, b)).findFirst();
    }

    /** Finds a dialogue option of any suspect by id. */
    public Optional<DialogueOption> findDialogue(String dialogueId) {
        for (Suspect suspect : suspects) {
            for (DialogueOption option : suspect.getDialogue()) {
                if (option.getId().equals(dialogueId)) {
                    return Optional.of(option);
                }
            }
        }
        return Optional.empty();
    }

    /** @return {@code true} if the id belongs to an evidence item or a suspect of this case */
    public boolean isBoardItem(String itemId) {
        return findEvidence(itemId).isPresent() || findSuspect(itemId).isPresent();
    }

    /** Human readable name of an evidence item or suspect (used in feedback messages). */
    public String displayNameOf(String itemId) {
        Optional<Evidence> e = findEvidence(itemId);
        if (e.isPresent()) {
            return e.get().getName();
        }
        return findSuspect(itemId).map(GameCharacter::getName).orElse(itemId);
    }

    public boolean isCulprit(String suspectId) {
        return culpritId != null && culpritId.equals(suspectId);
    }

    public boolean isProvingEvidence(String evidenceId) {
        return provingEvidence.contains(evidenceId);
    }

    /** Total number of dialogue options across all suspects. */
    public int getDialogueCount() {
        int count = 0;
        for (Suspect suspect : suspects) {
            count += suspect.getDialogue().size();
        }
        return count;
    }

    // ---------------------------------------------------------------- getters

    public String getId() { return id; }
    public int getNumber() { return number; }
    public String getTitle() { return title; }
    public Difficulty getDifficulty() { return difficulty; }
    public String getLocation() { return location; }
    public String getSceneName() { return sceneName; }
    public String getVictim() { return victim; }
    public String getSummary() { return summary; }
    public String getBriefing() { return briefing; }
    public String getCoverImage() { return coverImage; }
    public String getSceneImage() { return sceneImage; }
    public List<String> getObjectives() { return objectives; }
    public List<Suspect> getSuspects() { return Collections.unmodifiableList(suspects); }
    public List<Evidence> getEvidence() { return Collections.unmodifiableList(evidence); }
    public List<ClueConnection> getConnections() { return Collections.unmodifiableList(connections); }
    public List<String> getTimeline() { return Collections.unmodifiableList(timeline); }
    public String getCulpritId() { return culpritId; }
    public Set<String> getProvingEvidence() { return Collections.unmodifiableSet(provingEvidence); }
    public String getMotive() { return motive; }
    public String getExplanation() { return explanation; }
    public String getEndingPerfect() { return endingPerfect; }
    public String getEndingStandard() { return endingStandard; }
    public String getEndingFailed() { return endingFailed; }

    /** "CASE 01" style label. */
    public String getNumberLabel() {
        return String.format("CASE %02d", number);
    }

    @Override
    public String toString() {
        return getNumberLabel() + ": " + title;
    }
}

// ======================================================================
// model/Detective.java
// ======================================================================
/**
 * Detective - the player profile.
 *
 * <p><b>Inheritance:</b> extends {@link GameCharacter}; the player name doubles as the id.<br>
 * <b>Encapsulation:</b> score, solved-case count and achievements are private. The score can
 * only be changed through {@link #setTotalScore(int)}, which rejects negative values.<br>
 * <b>Polymorphism:</b> overrides {@link #getRole()}, {@link #interact()} and
 * {@link #getDescription()}.</p>
 *
 * <p><b>players.txt record format</b> (one line per player, fields separated by "|"):</p>
 * <pre>name|totalScore|casesSolved|ACHIEVEMENT1,ACHIEVEMENT2|createdDate|lastPlayed</pre>
 */
class Detective extends GameCharacter implements Saveable {

    /** Format used for dates inside the data files. */
    public static final DateTimeFormatter DATE_FORMAT = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");

    /** Allowed player names: 3-16 characters, letters, digits and underscore. */
    private static final Pattern NAME_PATTERN = Pattern.compile("[A-Za-z0-9_]{3,16}");

    private int totalScore;
    private int casesSolved;
    private final Set<Achievement> achievements = EnumSet.noneOf(Achievement.class);
    private final LocalDateTime createdDate;
    private LocalDateTime lastPlayed;

    /**
     * Creates a brand-new detective profile.
     *
     * @param name player name (validated with {@link #validateName(String)})
     */
    public Detective(String name) {
        this(name, 0, 0, LocalDateTime.now(), LocalDateTime.now());
    }

    /**
     * Full constructor used when a profile is loaded from players.txt.
     */
    public Detective(String name, int totalScore, int casesSolved,
                     LocalDateTime createdDate, LocalDateTime lastPlayed) {
        super(validateName(name), name, "");
        setTotalScore(totalScore);
        setCasesSolved(casesSolved);
        this.createdDate = createdDate == null ? LocalDateTime.now() : createdDate;
        this.lastPlayed = lastPlayed == null ? this.createdDate : lastPlayed;
    }

    /**
     * Validates a player name.
     *
     * @param name the proposed name
     * @return the trimmed name
     * @throws IllegalArgumentException when the name is empty, too short/long or has invalid characters
     */
    public static String validateName(String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Please enter a detective name.");
        }
        String trimmed = name.trim();
        if (!NAME_PATTERN.matcher(trimmed).matches()) {
            throw new IllegalArgumentException(
                    "Names must be 3-16 characters and use only letters, digits or underscore.");
        }
        return trimmed;
    }

    public int getTotalScore() {
        return totalScore;
    }

    /**
     * @param totalScore new total score
     * @throws IllegalArgumentException if the score is negative
     */
    public void setTotalScore(int totalScore) {
        if (totalScore < 0) {
            throw new IllegalArgumentException("Score cannot be negative");
        }
        this.totalScore = totalScore;
    }

    public int getCasesSolved() {
        return casesSolved;
    }

    public void setCasesSolved(int casesSolved) {
        if (casesSolved < 0) {
            throw new IllegalArgumentException("Solved case count cannot be negative");
        }
        this.casesSolved = casesSolved;
    }

    /** @return read-only view of the earned achievements */
    public Set<Achievement> getAchievements() {
        return Collections.unmodifiableSet(achievements);
    }

    /**
     * Adds an achievement.
     *
     * @return {@code true} if it was newly earned
     */
    public boolean addAchievement(Achievement achievement) {
        return achievement != null && achievements.add(achievement);
    }

    public LocalDateTime getCreatedDate() {
        return createdDate;
    }

    public LocalDateTime getLastPlayed() {
        return lastPlayed;
    }

    /** Marks the profile as played right now. */
    public void touch() {
        this.lastPlayed = LocalDateTime.now();
    }

    /** @return the career rank derived from the total score */
    public DetectiveRank getRank() {
        return DetectiveRank.fromScore(totalScore);
    }

    @Override
    public String getRole() {
        return "Detective";
    }

    @Override
    public String interact() {
        return "Detective " + getName() + " reporting for duty. Rank: " + getRank().getTitle() + ".";
    }

    @Override
    public String getDescription() {
        return getName() + " - " + getRank().getTitle() + " (" + totalScore + " pts, "
                + casesSolved + " case(s) solved)";
    }

    @Override
    public List<String> toRecordLines() {
        List<String> names = new ArrayList<>();
        for (Achievement achievement : achievements) {
            names.add(achievement.name());
        }
        String line = getName() + "|" + totalScore + "|" + casesSolved + "|"
                + String.join(",", names) + "|" + createdDate.format(DATE_FORMAT) + "|"
                + lastPlayed.format(DATE_FORMAT);
        return List.of(line);
    }
}

// ======================================================================
// model/DetectiveRank.java
// ======================================================================
/**
 * DetectiveRank - career rank of a player, derived from the total score.
 *
 * <p>The thresholds are explicit so the ranking is predictable and testable:</p>
 * <pre>
 *   Rookie            0 - 1 499 points
 *   Junior Detective  1 500 - 3 999
 *   Investigator      4 000 - 6 999
 *   Senior Detective  7 000 - 9 999
 *   Master Detective  10 000 and above
 * </pre>
 */
enum DetectiveRank {
    ROOKIE("Rookie", 0),
    JUNIOR("Junior Detective", 1_500),
    INVESTIGATOR("Investigator", 4_000),
    SENIOR("Senior Detective", 7_000),
    MASTER("Master Detective", 10_000);

    private final String title;
    private final int minimumScore;

    DetectiveRank(String title, int minimumScore) {
        this.title = title;
        this.minimumScore = minimumScore;
    }

    public String getTitle() {
        return title;
    }

    public int getMinimumScore() {
        return minimumScore;
    }

    /**
     * Finds the highest rank whose threshold is reached by the given score.
     *
     * @param totalScore the player's total score
     * @return the matching rank (never {@code null})
     */
    public static DetectiveRank fromScore(int totalScore) {
        DetectiveRank result = ROOKIE;
        for (DetectiveRank rank : values()) {
            if (totalScore >= rank.minimumScore) {
                result = rank;
            }
        }
        return result;
    }

    @Override
    public String toString() {
        return title;
    }
}

// ======================================================================
// model/DialogueOption.java
// ======================================================================
/**
 * DialogueOption - one question the detective can ask a suspect, with the suspect's
 * predefined answer.
 *
 * <p>Some questions are "confrontations": they need a specific piece of evidence. They stay
 * hidden until the evidence is in the inventory, which makes the interrogation
 * context-sensitive instead of random.</p>
 */
class DialogueOption {

    private final String id;
    private final String suspectId;
    private final String question;
    private final String answer;
    /** Evidence id required before the question appears, or {@code null} for an open question. */
    private final String requiredEvidenceId;

    public DialogueOption(String id, String suspectId, String question, String answer, String requiredEvidenceId) {
        if (id == null || id.isBlank() || question == null || question.isBlank()
                || answer == null || answer.isBlank()) {
            throw new IllegalArgumentException("Dialogue option needs an id, a question and an answer");
        }
        this.id = id.trim();
        this.suspectId = suspectId;
        this.question = question;
        this.answer = answer;
        this.requiredEvidenceId = (requiredEvidenceId == null || requiredEvidenceId.isBlank())
                ? null : requiredEvidenceId.trim();
    }

    public String getId() {
        return id;
    }

    public String getSuspectId() {
        return suspectId;
    }

    public String getQuestion() {
        return question;
    }

    public String getAnswer() {
        return answer;
    }

    public String getRequiredEvidenceId() {
        return requiredEvidenceId;
    }

    /** @return {@code true} when the question confronts the suspect with evidence */
    public boolean isConfrontation() {
        return requiredEvidenceId != null;
    }

    /**
     * @param collectedEvidence ids of the evidence currently in the inventory
     * @return {@code true} if the question may be asked
     */
    public boolean isUnlocked(Set<String> collectedEvidence) {
        return requiredEvidenceId == null || collectedEvidence.contains(requiredEvidenceId);
    }
}

// ======================================================================
// model/Difficulty.java
// ======================================================================
/**
 * Difficulty - the built-in difficulty of a case.
 *
 * <p>The difficulty sets the score multiplier and the "par time" used for the time bonus.</p>
 */
enum Difficulty {
    EASY("Easy", 1.0, 15),
    MEDIUM("Medium", 1.2, 20),
    HARD("Hard", 1.5, 25);

    private final String label;
    private final double scoreMultiplier;
    private final int parMinutes;

    Difficulty(String label, double scoreMultiplier, int parMinutes) {
        this.label = label;
        this.scoreMultiplier = scoreMultiplier;
        this.parMinutes = parMinutes;
    }

    public String getLabel() {
        return label;
    }

    public double getScoreMultiplier() {
        return scoreMultiplier;
    }

    public int getParMinutes() {
        return parMinutes;
    }

    public int getParSeconds() {
        return parMinutes * 60;
    }

    /** Parses the value written in a case data file. */
    public static Difficulty parse(String text) {
        if (text == null) {
            throw new IllegalArgumentException("Difficulty missing");
        }
        return Difficulty.valueOf(text.trim().toUpperCase());
    }
}

// ======================================================================
// model/DocumentEvidence.java
// ======================================================================
/**
 * DocumentEvidence - paper or electronic records (receipts, letters, logs).
 *
 * <p><b>Polymorphism:</b> analysis is a questioned-document examination. The type-specific
 * {@code detail} field holds the date printed on the document.</p>
 */
class DocumentEvidence extends Evidence {

    DocumentEvidence(Builder builder) {
        super(builder);
    }

    @Override
    public EvidenceType getType() {
        return EvidenceType.DOCUMENT;
    }

    @Override
    public String analyze() {
        return "QUESTIONED DOCUMENT EXAMINATION\n"
                + "Document: " + getName() + "\n"
                + "Dated: " + getDetail() + "\n"
                + "Procedure: ink and handwriting comparison, record cross-check.\n\n"
                + "FINDING: " + getFinding();
    }

    @Override
    public String getDescription() {
        return "Document. " + super.getDescription();
    }
}

// ======================================================================
// model/Evidence.java
// ======================================================================
/**
 * Evidence - abstract base class of every clue found at a crime scene.
 *
 * <p><b>Abstraction:</b> the class is abstract and declares {@link #analyze()} and
 * {@link #getType()} without implementing them. The UI works with {@code Evidence}
 * references only and never needs to know which concrete clue it is showing.<br>
 * <b>Inheritance:</b> {@link PhysicalEvidence}, {@link FingerprintEvidence},
 * {@link DocumentEvidence} and {@link CCTVFootage} extend this class.<br>
 * <b>Polymorphism:</b> calling {@code evidence.analyze()} runs a different laboratory
 * procedure (materials lab, fingerprint database, document examination, video enhancement)
 * depending on the real object type.<br>
 * <b>Encapsulation:</b> all fields are private and final; the clue cannot be altered after
 * the case file has been loaded.</p>
 */
abstract class Evidence {

    private final String id;
    private final String name;
    private final String description;
    private final String location;
    private final String imagePath;
    /** Name of the object on the crime-scene picture that hides the clue (e.g. "Wall Safe"). */
    private final String sceneObject;
    /** Position of the clickable hotspot on the 1600 x 900 crime scene picture. */
    private final double hotspotX;
    private final double hotspotY;
    private final List<String> possibleConnections;
    private final String notes;
    /** Case-specific result revealed by the laboratory analysis. */
    private final String finding;
    /** Type-specific detail (material, surface, document date, camera name ...). */
    private final String detail;

    protected Evidence(Builder builder) {
        if (builder.id == null || builder.id.isBlank() || builder.name == null || builder.name.isBlank()) {
            throw new IllegalArgumentException("Evidence requires an id and a name");
        }
        if (builder.hotspotX < 0 || builder.hotspotX > 1600 || builder.hotspotY < 0 || builder.hotspotY > 900) {
            throw new IllegalArgumentException("Hotspot for " + builder.id + " is outside the scene");
        }
        this.id = builder.id.trim();
        this.name = builder.name.trim();
        this.description = nullToEmpty(builder.description);
        this.location = nullToEmpty(builder.location);
        this.imagePath = nullToEmpty(builder.imagePath);
        this.sceneObject = nullToEmpty(builder.sceneObject);
        this.hotspotX = builder.hotspotX;
        this.hotspotY = builder.hotspotY;
        this.possibleConnections = builder.possibleConnections == null
                ? List.of() : List.copyOf(builder.possibleConnections);
        this.notes = nullToEmpty(builder.notes);
        this.finding = nullToEmpty(builder.finding);
        this.detail = nullToEmpty(builder.detail);
    }

    private static String nullToEmpty(String value) {
        return value == null ? "" : value;
    }

    /** @return the category of this clue */
    public abstract EvidenceType getType();

    /**
     * Runs the type-specific laboratory analysis.
     *
     * @return a multi-line analysis report
     */
    public abstract String analyze();

    /**
     * @return a description of the clue; subclasses add their own wording
     */
    public String getDescription() {
        return description;
    }

    public String getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getRawDescription() {
        return description;
    }

    public String getLocation() {
        return location;
    }

    public String getImagePath() {
        return imagePath;
    }

    public String getSceneObject() {
        return sceneObject;
    }

    public double getHotspotX() {
        return hotspotX;
    }

    public double getHotspotY() {
        return hotspotY;
    }

    public List<String> getPossibleConnections() {
        return Collections.unmodifiableList(possibleConnections);
    }

    public String getNotes() {
        return notes;
    }

    protected String getFinding() {
        return finding;
    }

    protected String getDetail() {
        return detail;
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) {
            return true;
        }
        if (!(other instanceof Evidence)) {
            return false;
        }
        return id.equals(((Evidence) other).id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public String toString() {
        return id + " - " + name;
    }

    /**
     * Builder used by the case loader so that the long constructor stays readable.
     * (Builder pattern - Joshua Bloch, "Effective Java", 3rd ed., Item 2.)
     */
    public static class Builder {
        private String id;
        private String name;
        private String description;
        private String location;
        private String imagePath;
        private String sceneObject;
        private double hotspotX;
        private double hotspotY;
        private List<String> possibleConnections;
        private String notes;
        private String finding;
        private String detail;

        public Builder id(String value) { this.id = value; return this; }
        public Builder name(String value) { this.name = value; return this; }
        public Builder description(String value) { this.description = value; return this; }
        public Builder location(String value) { this.location = value; return this; }
        public Builder imagePath(String value) { this.imagePath = value; return this; }
        public Builder sceneObject(String value) { this.sceneObject = value; return this; }
        public Builder hotspot(double x, double y) { this.hotspotX = x; this.hotspotY = y; return this; }
        public Builder possibleConnections(List<String> value) { this.possibleConnections = value; return this; }
        public Builder notes(String value) { this.notes = value; return this; }
        public Builder finding(String value) { this.finding = value; return this; }
        public Builder detail(String value) { this.detail = value; return this; }

        /**
         * Creates the concrete subclass that matches the type (simple factory).
         *
         * @param type the evidence category
         * @return the new evidence object
         */
        public Evidence build(EvidenceType type) {
            switch (type) {
                case PHYSICAL:
                    return new PhysicalEvidence(this);
                case FINGERPRINT:
                    return new FingerprintEvidence(this);
                case DOCUMENT:
                    return new DocumentEvidence(this);
                case CCTV:
                    return new CCTVFootage(this);
                default:
                    throw new IllegalArgumentException("Unsupported evidence type " + type);
            }
        }
    }
}

// ======================================================================
// model/EvidenceType.java
// ======================================================================
/**
 * EvidenceType - the categories of evidence. Each category maps to one concrete
 * {@link Evidence} subclass that analyses the clue in its own way.
 */
enum EvidenceType {
    PHYSICAL("Physical Evidence"),
    FINGERPRINT("Fingerprint"),
    DOCUMENT("Document"),
    CCTV("CCTV Footage");

    private final String label;

    EvidenceType(String label) {
        this.label = label;
    }

    public String getLabel() {
        return label;
    }

    /**
     * Parses a type name from the case data file.
     *
     * @throws IllegalArgumentException for an unknown type
     */
    public static EvidenceType parse(String text) {
        if (text == null) {
            throw new IllegalArgumentException("Evidence type missing");
        }
        return EvidenceType.valueOf(text.trim().toUpperCase());
    }
}

// ======================================================================
// model/FingerprintEvidence.java
// ======================================================================
/**
 * FingerprintEvidence - a latent print lifted from a surface.
 *
 * <p><b>Polymorphism:</b> analysis compares the ridge pattern with the fingerprint database.
 * The type-specific {@code detail} field holds the surface the print was lifted from.</p>
 */
class FingerprintEvidence extends Evidence {

    FingerprintEvidence(Builder builder) {
        super(builder);
    }

    @Override
    public EvidenceType getType() {
        return EvidenceType.FINGERPRINT;
    }

    @Override
    public String analyze() {
        return "AUTOMATED FINGERPRINT IDENTIFICATION (AFIS)\n"
                + "Surface: " + getDetail() + "\n"
                + "Procedure: powder lift, ridge enhancement, 16-point comparison.\n\n"
                + "MATCH RESULT: " + getFinding();
    }

    @Override
    public String getDescription() {
        return "Latent fingerprint. " + super.getDescription();
    }
}

// ======================================================================
// model/GameCharacter.java
// ======================================================================
/**
 * GameCharacter - abstract parent of every person who appears in the game.
 *
 * <p><b>OOP pillars shown here:</b></p>
 * <ul>
 *     <li><b>Abstraction</b> - the class is abstract; a "generic character" can never be created.
 *         Each concrete character must say what its role is and how it reacts when the player
 *         interacts with it.</li>
 *     <li><b>Encapsulation</b> - the identifier, name and portrait are private and only reachable
 *         through getters; the constructor validates them so an invalid character cannot exist.</li>
 *     <li><b>Inheritance</b> - {@link Detective} (the player) and {@link Suspect} extend this class
 *         and reuse its fields and validation.</li>
 *     <li><b>Polymorphism</b> - {@link #getRole()}, {@link #interact()} and
 *         {@link #getDescription()} are overridden by the subclasses. The interrogation screen
 *         calls them through a {@code GameCharacter} reference.</li>
 * </ul>
 */
abstract class GameCharacter {

    /** Unique identifier of the character inside its case (e.g. "S1") or the player name. */
    private final String id;
    /** Display name shown in the user interface. */
    private final String name;
    /** Classpath location of the portrait image (may be empty for the player). */
    private final String portraitPath;

    /**
     * Creates a character after validating the mandatory values.
     *
     * @param id           unique identifier, must not be blank
     * @param name         display name, must not be blank
     * @param portraitPath image path inside the resources folder (may be empty)
     * @throws IllegalArgumentException if the id or name is blank
     */
    protected GameCharacter(String id, String name, String portraitPath) {
        if (id == null || id.isBlank()) {
            throw new IllegalArgumentException("Character id must not be empty");
        }
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Character name must not be empty");
        }
        this.id = id.trim();
        this.name = name.trim();
        this.portraitPath = portraitPath == null ? "" : portraitPath.trim();
    }

    public String getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getPortraitPath() {
        return portraitPath;
    }

    /**
     * @return the role of the character in the story (e.g. "Detective", "Suspect")
     */
    public abstract String getRole();

    /**
     * Polymorphic interaction: what the character says or does when the player engages with it.
     *
     * @return a line of text describing the interaction
     */
    public abstract String interact();

    /**
     * Default description; subclasses override it to add their own details.
     *
     * @return a short description of the character
     */
    public String getDescription() {
        return name + " - " + getRole();
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) {
            return true;
        }
        if (other == null || getClass() != other.getClass()) {
            return false;
        }
        return id.equals(((GameCharacter) other).id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(getClass(), id);
    }

    @Override
    public String toString() {
        return getDescription();
    }
}

// ======================================================================
// model/GameDifficulty.java
// ======================================================================
/**
 * GameDifficulty - the player's difficulty preference chosen in the Settings screen.
 *
 * <p>It controls how many hints are available per case and how many accusations the player
 * may make before the case is lost.</p>
 */
enum GameDifficulty {
    RELAXED("Relaxed", 5, 3),
    NORMAL("Normal", 3, 3),
    HARD("Hard", 1, 2);

    private final String label;
    private final int hintsPerCase;
    private final int accusationAttempts;

    GameDifficulty(String label, int hintsPerCase, int accusationAttempts) {
        this.label = label;
        this.hintsPerCase = hintsPerCase;
        this.accusationAttempts = accusationAttempts;
    }

    public String getLabel() {
        return label;
    }

    public int getHintsPerCase() {
        return hintsPerCase;
    }

    public int getAccusationAttempts() {
        return accusationAttempts;
    }

    /** Finds a value by its label or enum name; returns NORMAL if unknown. */
    public static GameDifficulty fromText(String text) {
        if (text != null) {
            for (GameDifficulty value : values()) {
                if (value.name().equalsIgnoreCase(text.trim()) || value.label.equalsIgnoreCase(text.trim())) {
                    return value;
                }
            }
        }
        return NORMAL;
    }

    @Override
    public String toString() {
        return label + " (" + hintsPerCase + " hints, " + accusationAttempts + " attempts)";
    }
}

// ======================================================================
// model/GameSettings.java
// ======================================================================
/**
 * GameSettings - user preferences stored in settings.txt.
 *
 * <p><b>Encapsulation:</b> every setter validates its input (for example the volumes must be
 * between 0.0 and 1.0) so the rest of the game can trust the values.</p>
 *
 * <p><b>settings.txt format</b> (key=value):</p>
 * <pre>
 * musicVolume=0.60
 * sfxVolume=0.80
 * fullScreen=false
 * difficulty=NORMAL
 * theme=MIDNIGHT
 * currentPlayer=DetectivePro
 * </pre>
 */
class GameSettings implements Saveable {

    public static final double DEFAULT_MUSIC = 0.55;
    public static final double DEFAULT_SFX = 0.80;

    private double musicVolume = DEFAULT_MUSIC;
    private double sfxVolume = DEFAULT_SFX;
    private boolean fullScreen;
    private GameDifficulty difficulty = GameDifficulty.NORMAL;
    private Theme theme = Theme.MIDNIGHT;
    private String currentPlayer = "";

    public double getMusicVolume() {
        return musicVolume;
    }

    /** @throws IllegalArgumentException if the value is outside 0.0 - 1.0 */
    public void setMusicVolume(double musicVolume) {
        this.musicVolume = checkVolume(musicVolume);
    }

    public double getSfxVolume() {
        return sfxVolume;
    }

    public void setSfxVolume(double sfxVolume) {
        this.sfxVolume = checkVolume(sfxVolume);
    }

    private static double checkVolume(double value) {
        if (Double.isNaN(value) || value < 0.0 || value > 1.0) {
            throw new IllegalArgumentException("Volume must be between 0 and 1");
        }
        return value;
    }

    public boolean isFullScreen() {
        return fullScreen;
    }

    public void setFullScreen(boolean fullScreen) {
        this.fullScreen = fullScreen;
    }

    public GameDifficulty getDifficulty() {
        return difficulty;
    }

    public void setDifficulty(GameDifficulty difficulty) {
        if (difficulty == null) {
            throw new IllegalArgumentException("Difficulty must not be null");
        }
        this.difficulty = difficulty;
    }

    public Theme getTheme() {
        return theme;
    }

    public void setTheme(Theme theme) {
        if (theme == null) {
            throw new IllegalArgumentException("Theme must not be null");
        }
        this.theme = theme;
    }

    public String getCurrentPlayer() {
        return currentPlayer;
    }

    public void setCurrentPlayer(String currentPlayer) {
        this.currentPlayer = currentPlayer == null ? "" : currentPlayer.trim();
    }

    /** Restores the default preferences but keeps the selected player profile. */
    public void resetToDefaults() {
        musicVolume = DEFAULT_MUSIC;
        sfxVolume = DEFAULT_SFX;
        fullScreen = false;
        difficulty = GameDifficulty.NORMAL;
        theme = Theme.MIDNIGHT;
    }

    /** @return an independent copy (used by the Settings screen to allow "cancel") */
    public GameSettings copy() {
        GameSettings copy = new GameSettings();
        copy.musicVolume = musicVolume;
        copy.sfxVolume = sfxVolume;
        copy.fullScreen = fullScreen;
        copy.difficulty = difficulty;
        copy.theme = theme;
        copy.currentPlayer = currentPlayer;
        return copy;
    }

    @Override
    public List<String> toRecordLines() {
        List<String> lines = new ArrayList<>();
        lines.add("musicVolume=" + String.format(java.util.Locale.ROOT, "%.2f", musicVolume));
        lines.add("sfxVolume=" + String.format(java.util.Locale.ROOT, "%.2f", sfxVolume));
        lines.add("fullScreen=" + fullScreen);
        lines.add("difficulty=" + difficulty.name());
        lines.add("theme=" + theme.name());
        lines.add("currentPlayer=" + currentPlayer);
        return lines;
    }

    /**
     * Builds settings from stored key/value pairs. Invalid individual values are reported by
     * the thrown exception so the caller can log them and fall back to defaults.
     *
     * @throws NumberFormatException    if a volume is not a number
     * @throws IllegalArgumentException if a volume is out of range
     */
    public static GameSettings fromValues(Map<String, String> values) {
        GameSettings settings = new GameSettings();
        if (values.containsKey("musicVolume")) {
            settings.setMusicVolume(Double.parseDouble(values.get("musicVolume").trim()));
        }
        if (values.containsKey("sfxVolume")) {
            settings.setSfxVolume(Double.parseDouble(values.get("sfxVolume").trim()));
        }
        settings.setFullScreen(Boolean.parseBoolean(values.getOrDefault("fullScreen", "false").trim()));
        settings.setDifficulty(GameDifficulty.fromText(values.get("difficulty")));
        settings.setTheme(Theme.fromText(values.get("theme")));
        settings.setCurrentPlayer(values.getOrDefault("currentPlayer", ""));
        return settings;
    }
}

// ======================================================================
// model/InvestigationState.java
// ======================================================================
/**
 * InvestigationState - everything the player has done in the case currently being played.
 *
 * <p>This is the object that is written to progress.txt by the "Save Game" button and
 * restored by "Continue Game".</p>
 *
 * <p><b>Encapsulation:</b> the collections are private and exposed only as read-only views.
 * They can be changed only through intent-revealing methods such as {@link #collect(String)},
 * which also prevents duplicates (a {@link LinkedHashSet} keeps the discovery order).</p>
 *
 * <p><b>progress.txt block format</b> (written between [SAVE] and [END] by the repository):</p>
 * <pre>
 * player=DetectivePro
 * caseId=CASE02
 * elapsedSeconds=512
 * collected=E01,E03
 * analyzed=E01
 * questions=S1Q1,S2Q3
 * connections=E01|E03;E02|S1
 * wrongConnections=1
 * hintsUsed=0
 * attemptsUsed=0
 * lastPlayed=2026-10-24 18:30
 * </pre>
 */
class InvestigationState implements Saveable {

    private final String playerName;
    private final String caseId;
    private final Set<String> collectedEvidence = new LinkedHashSet<>();
    private final Set<String> analyzedEvidence = new LinkedHashSet<>();
    private final Set<String> askedQuestions = new LinkedHashSet<>();
    private final Set<String> foundConnections = new LinkedHashSet<>();
    private int wrongConnections;
    private int hintsUsed;
    private int attemptsUsed;
    private long elapsedSeconds;
    private LocalDateTime lastPlayed;

    public InvestigationState(String playerName, String caseId) {
        if (playerName == null || playerName.isBlank() || caseId == null || caseId.isBlank()) {
            throw new IllegalArgumentException("Investigation needs a player and a case");
        }
        this.playerName = playerName;
        this.caseId = caseId;
        this.lastPlayed = LocalDateTime.now();
    }

    // ------------------------------------------------------------ mutators with rules

    /** @return {@code true} if the evidence was not collected before */
    public boolean collect(String evidenceId) {
        return collectedEvidence.add(evidenceId);
    }

    public boolean isCollected(String evidenceId) {
        return collectedEvidence.contains(evidenceId);
    }

    /** @return {@code true} if this is the first analysis of the item */
    public boolean markAnalyzed(String evidenceId) {
        return analyzedEvidence.add(evidenceId);
    }

    public boolean isAnalyzed(String evidenceId) {
        return analyzedEvidence.contains(evidenceId);
    }

    /** @return {@code true} if the question had not been asked before */
    public boolean markAsked(String dialogueId) {
        return askedQuestions.add(dialogueId);
    }

    public boolean isAsked(String dialogueId) {
        return askedQuestions.contains(dialogueId);
    }

    /** @return {@code true} if the connection key is new */
    public boolean addConnection(String connectionKey) {
        return foundConnections.add(connectionKey);
    }

    public boolean hasConnection(String connectionKey) {
        return foundConnections.contains(connectionKey);
    }

    public void registerWrongConnection() {
        wrongConnections++;
    }

    public void registerHint() {
        hintsUsed++;
    }

    public void registerFailedAttempt() {
        attemptsUsed++;
    }

    /** Adds time spent investigating (called once per second by the clock). */
    public void addElapsedSeconds(long seconds) {
        if (seconds < 0) {
            throw new IllegalArgumentException("Elapsed time cannot go backwards");
        }
        elapsedSeconds += seconds;
    }

    public void touch() {
        lastPlayed = LocalDateTime.now();
    }

    // ------------------------------------------------------------ getters

    public String getPlayerName() { return playerName; }
    public String getCaseId() { return caseId; }
    public Set<String> getCollectedEvidence() { return Collections.unmodifiableSet(collectedEvidence); }
    public Set<String> getAnalyzedEvidence() { return Collections.unmodifiableSet(analyzedEvidence); }
    public Set<String> getAskedQuestions() { return Collections.unmodifiableSet(askedQuestions); }
    public Set<String> getFoundConnections() { return Collections.unmodifiableSet(foundConnections); }
    public int getWrongConnections() { return wrongConnections; }
    public int getHintsUsed() { return hintsUsed; }
    public int getAttemptsUsed() { return attemptsUsed; }
    public long getElapsedSeconds() { return elapsedSeconds; }
    public LocalDateTime getLastPlayed() { return lastPlayed; }

    // ------------------------------------------------------------ persistence

    @Override
    public List<String> toRecordLines() {
        List<String> lines = new ArrayList<>();
        lines.add("player=" + playerName);
        lines.add("caseId=" + caseId);
        lines.add("elapsedSeconds=" + elapsedSeconds);
        lines.add("collected=" + String.join(",", collectedEvidence));
        lines.add("analyzed=" + String.join(",", analyzedEvidence));
        lines.add("questions=" + String.join(",", askedQuestions));
        lines.add("connections=" + String.join(";", foundConnections));
        lines.add("wrongConnections=" + wrongConnections);
        lines.add("hintsUsed=" + hintsUsed);
        lines.add("attemptsUsed=" + attemptsUsed);
        lines.add("lastPlayed=" + lastPlayed.format(Detective.DATE_FORMAT));
        return lines;
    }

    /**
     * Rebuilds a state from the key/value pairs of a save block.
     *
     * @param values parsed key/value pairs
     * @return the restored state
     * @throws IllegalArgumentException      if a mandatory value is missing or negative
     * @throws NumberFormatException         if a number is not valid
     * @throws java.time.format.DateTimeParseException if the date is not valid
     */
    public static InvestigationState fromValues(Map<String, String> values) {
        InvestigationState state = new InvestigationState(required(values, "player"), required(values, "caseId"));
        state.elapsedSeconds = nonNegativeLong(values, "elapsedSeconds");
        state.collectedEvidence.addAll(split(values.get("collected"), ","));
        state.analyzedEvidence.addAll(split(values.get("analyzed"), ","));
        state.askedQuestions.addAll(split(values.get("questions"), ","));
        state.foundConnections.addAll(split(values.get("connections"), ";"));
        state.wrongConnections = (int) nonNegativeLong(values, "wrongConnections");
        state.hintsUsed = (int) nonNegativeLong(values, "hintsUsed");
        state.attemptsUsed = (int) nonNegativeLong(values, "attemptsUsed");
        String date = values.get("lastPlayed");
        if (date != null && !date.isBlank()) {
            state.lastPlayed = LocalDateTime.parse(date.trim(), Detective.DATE_FORMAT);
        }
        return state;
    }

    private static String required(Map<String, String> values, String key) {
        String value = values.get(key);
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("Missing value: " + key);
        }
        return value.trim();
    }

    private static long nonNegativeLong(Map<String, String> values, String key) {
        long number = Long.parseLong(required(values, key));
        if (number < 0) {
            throw new IllegalArgumentException("Negative value for " + key);
        }
        return number;
    }

    private static List<String> split(String text, String separator) {
        List<String> result = new ArrayList<>();
        if (text == null || text.isBlank()) {
            return result;
        }
        for (String part : text.split(java.util.regex.Pattern.quote(separator))) {
            if (!part.isBlank()) {
                result.add(part.trim());
            }
        }
        return result;
    }
}

// ======================================================================
// model/LeaderboardEntry.java
// ======================================================================
/**
 * LeaderboardEntry - one row of the leaderboard.
 *
 * <p>Implements {@link Comparable} so a list of entries can be sorted by the ranking rules:
 * highest total score first, then most cases solved, then alphabetical name.</p>
 *
 * <p><b>leaderboard.txt record format:</b></p>
 * <pre>rank|playerName|casesSolved|totalScore|rankTitle</pre>
 */
class LeaderboardEntry implements Comparable<LeaderboardEntry> {

    private int position;
    private final String playerName;
    private final int casesSolved;
    private final int totalScore;

    public LeaderboardEntry(String playerName, int casesSolved, int totalScore) {
        if (playerName == null || playerName.isBlank()) {
            throw new IllegalArgumentException("Leaderboard entry needs a name");
        }
        this.playerName = playerName;
        this.casesSolved = Math.max(0, casesSolved);
        this.totalScore = Math.max(0, totalScore);
    }

    public int getPosition() {
        return position;
    }

    public void setPosition(int position) {
        this.position = position;
    }

    public String getPlayerName() {
        return playerName;
    }

    public int getCasesSolved() {
        return casesSolved;
    }

    public int getTotalScore() {
        return totalScore;
    }

    public String getRankTitle() {
        return DetectiveRank.fromScore(totalScore).getTitle();
    }

    @Override
    public int compareTo(LeaderboardEntry other) {
        int byScore = Integer.compare(other.totalScore, totalScore);
        if (byScore != 0) {
            return byScore;
        }
        int byCases = Integer.compare(other.casesSolved, casesSolved);
        if (byCases != 0) {
            return byCases;
        }
        return playerName.compareToIgnoreCase(other.playerName);
    }

    /** @return the line written to leaderboard.txt */
    public String toRecord() {
        return position + "|" + playerName + "|" + casesSolved + "|" + totalScore + "|" + getRankTitle();
    }
}

// ======================================================================
// model/PhysicalEvidence.java
// ======================================================================
/**
 * PhysicalEvidence - a tangible object (a gem, a glass, a device ...).
 *
 * <p><b>Polymorphism:</b> analysis is a materials-laboratory examination. The type-specific
 * {@code detail} field holds the material the object is made of.</p>
 */
class PhysicalEvidence extends Evidence {

    PhysicalEvidence(Builder builder) {
        super(builder);
    }

    @Override
    public EvidenceType getType() {
        return EvidenceType.PHYSICAL;
    }

    @Override
    public String analyze() {
        return "FORENSIC MATERIALS LAB REPORT\n"
                + "Item: " + getName() + "\n"
                + "Material: " + getDetail() + "\n"
                + "Procedure: microscopy, density test and residue swab.\n\n"
                + "FINDING: " + getFinding();
    }

    @Override
    public String getDescription() {
        return "Physical item. " + super.getDescription();
    }
}

// ======================================================================
// model/Saveable.java
// ======================================================================
/**
 * Saveable - contract for every model object that can be written to the local data files.
 *
 * <p><b>OOP pillar - Abstraction:</b> the persistence layer does not need to know how a
 * {@link Detective}, a {@link CaseProgress}, an {@link InvestigationState} or the
 * {@link GameSettings} are laid out internally. It only asks each object for its text
 * representation through this interface and writes the lines to disk.</p>
 *
 * <p>Each implementing class documents its own record format in its class comment.</p>
 */
interface Saveable {

    /**
     * Converts the object into one or more plain-text lines that can be written to a file.
     *
     * @return the lines that represent this object (never {@code null})
     */
    List<String> toRecordLines();
}

// ======================================================================
// model/ScoreBreakdown.java
// ======================================================================
/**
 * ScoreBreakdown - immutable result of the score formula, kept line by line so the result
 * screen can show the player exactly where the points came from.
 *
 * <p>See {@link ScoreCalculator} for the formula.</p>
 */
final class ScoreBreakdown {

    private final int evidencePoints;
    private final int analysisPoints;
    private final int connectionPoints;
    private final int interrogationPoints;
    private final int verdictPoints;
    private final int supportPoints;
    private final int timeBonus;
    private final int hintPenalty;
    private final int connectionPenalty;
    private final int accusationPenalty;
    private final double multiplier;
    private final int total;

    public ScoreBreakdown(int evidencePoints, int analysisPoints, int connectionPoints, int interrogationPoints,
                          int verdictPoints, int supportPoints, int timeBonus, int hintPenalty,
                          int connectionPenalty, int accusationPenalty, double multiplier) {
        this.evidencePoints = evidencePoints;
        this.analysisPoints = analysisPoints;
        this.connectionPoints = connectionPoints;
        this.interrogationPoints = interrogationPoints;
        this.verdictPoints = verdictPoints;
        this.supportPoints = supportPoints;
        this.timeBonus = timeBonus;
        this.hintPenalty = hintPenalty;
        this.connectionPenalty = connectionPenalty;
        this.accusationPenalty = accusationPenalty;
        this.multiplier = multiplier;
        this.total = (int) Math.round(Math.max(0, getSubtotal()) * multiplier);
    }

    /** Sum of all bonuses minus all penalties, before the difficulty multiplier. */
    public int getSubtotal() {
        return evidencePoints + analysisPoints + connectionPoints + interrogationPoints + verdictPoints
                + supportPoints + timeBonus - hintPenalty - connectionPenalty - accusationPenalty;
    }

    public int getEvidencePoints() { return evidencePoints; }
    public int getAnalysisPoints() { return analysisPoints; }
    public int getConnectionPoints() { return connectionPoints; }
    public int getInterrogationPoints() { return interrogationPoints; }
    public int getVerdictPoints() { return verdictPoints; }
    public int getSupportPoints() { return supportPoints; }
    public int getTimeBonus() { return timeBonus; }
    public int getHintPenalty() { return hintPenalty; }
    public int getConnectionPenalty() { return connectionPenalty; }
    public int getAccusationPenalty() { return accusationPenalty; }
    public double getMultiplier() { return multiplier; }
    public int getTotal() { return total; }

    /** @return label/value pairs for the score table on the result screen */
    public List<String[]> toRows() {
        List<String[]> rows = new ArrayList<>();
        rows.add(new String[]{"Evidence collected", "+" + evidencePoints});
        rows.add(new String[]{"Evidence analysed", "+" + analysisPoints});
        rows.add(new String[]{"Clue connections", "+" + connectionPoints});
        rows.add(new String[]{"Interrogation", "+" + interrogationPoints});
        rows.add(new String[]{"Correct verdict", "+" + verdictPoints});
        rows.add(new String[]{"Supporting evidence", "+" + supportPoints});
        rows.add(new String[]{"Time bonus", "+" + timeBonus});
        rows.add(new String[]{"Hints used", penalty(hintPenalty)});
        rows.add(new String[]{"Wrong connections", penalty(connectionPenalty)});
        rows.add(new String[]{"Wrong accusations", penalty(accusationPenalty)});
        rows.add(new String[]{"Difficulty multiplier", "x" + multiplier});
        return rows;
    }

    private static String penalty(int value) {
        return value == 0 ? "0" : "-" + value;
    }
}

// ======================================================================
// model/Suspect.java
// ======================================================================
/**
 * Suspect - a person of interest in a case.
 *
 * <p><b>Inheritance:</b> extends {@link GameCharacter}.<br>
 * <b>Encapsulation:</b> the suspect's statement, alibi and dialogue tree are private. Note
 * that a suspect does <i>not</i> know whether it is the culprit - that information belongs
 * to the {@link CrimeCase} solution and is only checked by the verdict service.<br>
 * <b>Polymorphism:</b> {@link #interact()} returns the suspect's opening statement and
 * {@link #getDescription()} adds the occupation.</p>
 */
class Suspect extends GameCharacter {

    private final String occupation;
    private final String relationship;
    private final String statement;
    private final String alibi;
    /** Shown when the player wrongly accuses this suspect: explains why they are not guilty. */
    private final String exonerationNote;
    private final List<DialogueOption> dialogue = new ArrayList<>();

    public Suspect(String id, String name, String portraitPath, String occupation, String relationship,
                   String statement, String alibi, String exonerationNote) {
        super(id, name, portraitPath);
        this.occupation = occupation == null ? "" : occupation;
        this.relationship = relationship == null ? "" : relationship;
        this.statement = statement == null ? "" : statement;
        this.alibi = alibi == null ? "" : alibi;
        this.exonerationNote = exonerationNote == null ? "" : exonerationNote;
    }

    public String getOccupation() {
        return occupation;
    }

    public String getRelationship() {
        return relationship;
    }

    public String getStatement() {
        return statement;
    }

    public String getAlibi() {
        return alibi;
    }

    public String getExonerationNote() {
        return exonerationNote;
    }

    /** @return read-only list of the questions that can be asked to this suspect */
    public List<DialogueOption> getDialogue() {
        return Collections.unmodifiableList(dialogue);
    }

    /**
     * Adds a dialogue option (used by the case loader).
     *
     * @throws IllegalArgumentException if the option belongs to another suspect
     */
    public void addDialogue(DialogueOption option) {
        if (!getId().equals(option.getSuspectId())) {
            throw new IllegalArgumentException("Dialogue " + option.getId() + " does not belong to " + getId());
        }
        dialogue.add(option);
    }

    @Override
    public String getRole() {
        return "Suspect";
    }

    @Override
    public String interact() {
        return statement;
    }

    @Override
    public String getDescription() {
        return getName() + " - " + occupation;
    }
}

// ======================================================================
// model/Theme.java
// ======================================================================
/**
 * Theme - visual themes selectable in Settings. Each theme maps to a CSS style class that
 * redefines the colour variables declared in {@code detective.css}.
 */
enum Theme {
    MIDNIGHT("Midnight Gold (Default)", "theme-midnight"),
    NOIR("Noir Crimson", "theme-noir");

    private final String label;
    private final String styleClass;

    Theme(String label, String styleClass) {
        this.label = label;
        this.styleClass = styleClass;
    }

    public String getLabel() {
        return label;
    }

    public String getStyleClass() {
        return styleClass;
    }

    /** Parses a stored theme name, falling back to the default theme. */
    public static Theme fromText(String text) {
        if (text != null) {
            for (Theme theme : values()) {
                if (theme.name().equalsIgnoreCase(text.trim())) {
                    return theme;
                }
            }
        }
        return MIDNIGHT;
    }

    @Override
    public String toString() {
        return label;
    }
}

// ======================================================================
// model/VerdictResult.java
// ======================================================================
/**
 * VerdictResult - outcome of the final accusation, produced by the investigation service and
 * shown by the Case Solved / Case Failed screens.
 */
class VerdictResult {

    /** Possible outcomes of an accusation. */
    public enum Outcome {
        /** Correct culprit with at least two valid supporting evidence items. */
        SOLVED,
        /** The accused suspect is innocent; attempts remain. */
        WRONG_SUSPECT,
        /** Correct suspect but the evidence presented does not prove it; attempts remain. */
        INSUFFICIENT_EVIDENCE,
        /** The last allowed attempt was wrong - the case is lost and the truth is revealed. */
        CASE_FAILED
    }

    private final Outcome outcome;
    private final String caseId;
    private final String accusedName;
    private final String feedback;
    private final int attemptsRemaining;
    private final int penalty;
    private final ScoreBreakdown score;
    private final int accuracy;
    private final String grade;
    private final String ending;
    private final String revealedCulprit;
    private final List<Achievement> newAchievements;
    private final String unlockedCaseId;
    private final long elapsedSeconds;
    private final int evidenceCollected;
    private final int evidenceTotal;

    public VerdictResult(Outcome outcome, String caseId, String accusedName, String feedback,
                         int attemptsRemaining, int penalty, ScoreBreakdown score, int accuracy, String grade,
                         String ending, String revealedCulprit, List<Achievement> newAchievements,
                         String unlockedCaseId, long elapsedSeconds, int evidenceCollected, int evidenceTotal) {
        this.outcome = outcome;
        this.caseId = caseId;
        this.accusedName = accusedName;
        this.feedback = feedback;
        this.attemptsRemaining = attemptsRemaining;
        this.penalty = penalty;
        this.score = score;
        this.accuracy = accuracy;
        this.grade = grade;
        this.ending = ending;
        this.revealedCulprit = revealedCulprit;
        this.newAchievements = newAchievements == null ? List.of() : List.copyOf(newAchievements);
        this.unlockedCaseId = unlockedCaseId;
        this.elapsedSeconds = elapsedSeconds;
        this.evidenceCollected = evidenceCollected;
        this.evidenceTotal = evidenceTotal;
    }

    public boolean isSolved() {
        return outcome == Outcome.SOLVED;
    }

    public Outcome getOutcome() { return outcome; }
    public String getCaseId() { return caseId; }
    public String getAccusedName() { return accusedName; }
    public String getFeedback() { return feedback; }
    public int getAttemptsRemaining() { return attemptsRemaining; }
    public int getPenalty() { return penalty; }
    public ScoreBreakdown getScore() { return score; }
    public int getAccuracy() { return accuracy; }
    public String getGrade() { return grade; }
    public String getEnding() { return ending; }
    /** @return the real culprit's name - only set when the case is completely failed */
    public String getRevealedCulprit() { return revealedCulprit; }
    public List<Achievement> getNewAchievements() { return newAchievements; }
    public String getUnlockedCaseId() { return unlockedCaseId; }
    public long getElapsedSeconds() { return elapsedSeconds; }
    public int getEvidenceCollected() { return evidenceCollected; }
    public int getEvidenceTotal() { return evidenceTotal; }
}

// ======================================================================
// persistence/CaseStatusRepository.java
// ======================================================================
/**
 * CaseStatusRepository - stores which cases each player has unlocked or solved (cases.txt).
 *
 * <p><b>Format</b> (one line per player and case):</p>
 * <pre>playerName|caseId|caseTitle|LOCKED/UNLOCKED/SOLVED|bestScore|timesSolved</pre>
 *
 * <p>Damaged lines are skipped and logged; duplicate player/case pairs keep only the first
 * occurrence, which prevents duplicate data.</p>
 */
class CaseStatusRepository {

    private static final Logger LOG = Logger.getLogger(CaseStatusRepository.class.getName());

    static final List<String> HEADER = List.of(
            "# Detective Crime Investigation Game - case status per player",
            "# Format: player|caseId|caseTitle|status|bestScore|timesSolved");

    private final Path file;
    private final TextFileStore store;

    public CaseStatusRepository(Path file, TextFileStore store) {
        this.file = file;
        this.store = store;
    }

    /**
     * @return all valid rows keyed by "player(lower case)|caseId"
     * @throws IOException if the file cannot be read
     */
    public Map<String, CaseProgress> loadAll() throws IOException {
        Map<String, CaseProgress> rows = new LinkedHashMap<>();
        for (String line : store.readDataLines(file)) {
            try {
                String[] parts = line.split("\\|", -1);
                if (parts.length != 6) {
                    throw new IllegalArgumentException("Expected 6 fields but found " + parts.length);
                }
                CaseProgress progress = new CaseProgress(parts[0].trim(), parts[1].trim(), parts[2].trim(),
                        CaseStatus.valueOf(parts[3].trim().toUpperCase()),
                        Integer.parseInt(parts[4].trim()), Integer.parseInt(parts[5].trim()));
                rows.putIfAbsent(keyOf(progress.getPlayerName(), progress.getCaseId()), progress);
            } catch (IllegalArgumentException e) {
                LOG.log(Level.WARNING, "Skipping damaged line in cases.txt: " + line, e);
            }
        }
        return rows;
    }

    /** Builds the map key used for a player/case pair. */
    public static String keyOf(String player, String caseId) {
        return player.toLowerCase() + "|" + caseId;
    }

    /** Writes every row (atomic replacement). */
    public void saveAll(Collection<CaseProgress> rows) throws IOException {
        List<String> lines = new ArrayList<>(HEADER);
        for (CaseProgress row : rows) {
            lines.addAll(row.toRecordLines());
        }
        store.writeAtomically(file, lines);
    }
}

// ======================================================================
// persistence/DataPaths.java
// ======================================================================
/**
 * DataPaths - knows where every writable data file lives.
 *
 * <p>Save data is <b>never</b> written inside the packaged resources (they are read-only once
 * the game is packaged in a JAR). By default the files live in a {@code data} folder in the
 * working directory - the project folder when the game is started from IntelliJ IDEA or with
 * {@code run.sh}. The location can be changed with the system property
 * {@code -Ddetective.data.dir=...}; the unit tests use this to work in a temporary folder.</p>
 *
 * <pre>
 * data/
 *   players.txt      player profiles
 *   cases.txt        locked / unlocked / solved status of every case per player
 *   progress.txt     saved investigations (one block per player)
 *   leaderboard.txt  ranking generated from the player profiles
 *   settings.txt     audio / display / gameplay preferences
 *   logs/game.log    technical error log
 * </pre>
 */
final class DataPaths {

    /** System property that overrides the data folder. */
    public static final String DATA_DIR_PROPERTY = "detective.data.dir";

    private final Path root;

    public DataPaths(Path root) {
        if (root == null) {
            throw new IllegalArgumentException("Data folder must not be null");
        }
        this.root = root.toAbsolutePath().normalize();
    }

    /** @return paths for the default data folder (system property or ./data) */
    public static DataPaths fromDefaultLocation() {
        String override = System.getProperty(DATA_DIR_PROPERTY);
        if (override != null && !override.isBlank()) {
            return new DataPaths(Paths.get(override));
        }
        return new DataPaths(Assets.root().resolve("data"));
    }

    /**
     * Creates the data folder (and the logs folder) if they do not exist yet.
     *
     * @throws IOException if the folders cannot be created (e.g. no write permission)
     */
    public void ensureDirectories() throws IOException {
        Files.createDirectories(root);
        Files.createDirectories(root.resolve("logs"));
    }

    public Path root() { return root; }
    public Path players() { return root.resolve("players.txt"); }
    public Path cases() { return root.resolve("cases.txt"); }
    public Path progress() { return root.resolve("progress.txt"); }
    public Path leaderboard() { return root.resolve("leaderboard.txt"); }
    public Path settings() { return root.resolve("settings.txt"); }
    public Path logFile() { return root.resolve("logs").resolve("game.log"); }
}

// ======================================================================
// persistence/LeaderboardRepository.java
// ======================================================================
/**
 * LeaderboardRepository - reads and writes leaderboard.txt.
 *
 * <p><b>Format</b> (one ranked player per line):</p>
 * <pre>rank|playerName|casesSolved|totalScore|rankTitle</pre>
 *
 * <p>The file is regenerated from the player profiles every time a score changes, and the
 * Leaderboard screen reads it back. When reading, the list is sorted again, so even a
 * hand-edited file is always displayed in the correct order.</p>
 */
class LeaderboardRepository {

    private static final Logger LOG = Logger.getLogger(LeaderboardRepository.class.getName());

    static final List<String> HEADER = List.of(
            "# Detective Crime Investigation Game - leaderboard (generated from players.txt)",
            "# Format: rank|playerName|casesSolved|totalScore|rankTitle");

    private final Path file;
    private final TextFileStore store;

    public LeaderboardRepository(Path file, TextFileStore store) {
        this.file = file;
        this.store = store;
    }

    /** Writes the ranked entries. */
    public void save(List<LeaderboardEntry> entries) throws IOException {
        List<String> lines = new ArrayList<>(HEADER);
        for (LeaderboardEntry entry : entries) {
            lines.add(entry.toRecord());
        }
        store.writeAtomically(file, lines);
    }

    /**
     * Reads, validates and sorts the leaderboard.
     *
     * @throws IOException if the file cannot be read
     */
    public List<LeaderboardEntry> load() throws IOException {
        List<LeaderboardEntry> entries = new ArrayList<>();
        for (String line : store.readDataLines(file)) {
            try {
                String[] parts = line.split("\\|", -1);
                if (parts.length < 4) {
                    throw new IllegalArgumentException("Expected at least 4 fields");
                }
                entries.add(new LeaderboardEntry(parts[1].trim(),
                        Integer.parseInt(parts[2].trim()), Integer.parseInt(parts[3].trim())));
            } catch (IllegalArgumentException e) {
                LOG.log(Level.WARNING, "Skipping damaged leaderboard line: " + line, e);
            }
        }
        Collections.sort(entries);
        for (int i = 0; i < entries.size(); i++) {
            entries.get(i).setPosition(i + 1);
        }
        return entries;
    }
}

// ======================================================================
// persistence/PlayerRepository.java
// ======================================================================
/**
 * PlayerRepository - reads and writes the player profiles in players.txt.
 *
 * <p><b>Format</b> (one profile per line):</p>
 * <pre>name|totalScore|casesSolved|ACHIEVEMENTS(comma separated)|createdDate|lastPlayed</pre>
 *
 * <p><b>Robustness:</b> a damaged line (wrong number of fields, a score that is not a number,
 * an invalid date ...) is logged and skipped instead of crashing the game. Duplicate names
 * (ignoring case) are also skipped so the file can never contain the same player twice.</p>
 */
class PlayerRepository {

    private static final Logger LOG = Logger.getLogger(PlayerRepository.class.getName());

    static final List<String> HEADER = List.of(
            "# Detective Crime Investigation Game - player profiles",
            "# Format: name|totalScore|casesSolved|achievements|createdDate|lastPlayed");

    private final Path file;
    private final TextFileStore store;

    public PlayerRepository(Path file, TextFileStore store) {
        this.file = file;
        this.store = store;
    }

    /** @return {@code true} if players.txt already exists on disk */
    public boolean fileExists() {
        return Files.exists(file);
    }

    /**
     * Loads every valid profile.
     *
     * @return profiles keyed by lower-case name, in file order
     * @throws IOException if the file cannot be read
     */
    public Map<String, Detective> loadAll() throws IOException {
        Map<String, Detective> players = new LinkedHashMap<>();
        int lineNumber = 0;
        for (String line : store.readDataLines(file)) {
            lineNumber++;
            try {
                Detective detective = parse(line);
                String key = detective.getName().toLowerCase();
                if (players.containsKey(key)) {
                    LOG.warning("Duplicate player '" + detective.getName() + "' ignored in players.txt");
                    continue;
                }
                players.put(key, detective);
            } catch (IllegalArgumentException | DateTimeParseException e) {
                // NumberFormatException is a subclass of IllegalArgumentException.
                LOG.log(Level.WARNING, "Skipping damaged line " + lineNumber + " in players.txt: " + line, e);
            }
        }
        return players;
    }

    /**
     * Parses one line of players.txt.
     *
     * @throws IllegalArgumentException if the line is malformed (includes NumberFormatException)
     * @throws DateTimeParseException   if a date is invalid
     */
    static Detective parse(String line) {
        String[] parts = line.split("\\|", -1);
        if (parts.length != 6) {
            throw new IllegalArgumentException("Expected 6 fields but found " + parts.length);
        }
        Detective detective = new Detective(parts[0],
                Integer.parseInt(parts[1].trim()),
                Integer.parseInt(parts[2].trim()),
                LocalDateTime.parse(parts[4].trim(), Detective.DATE_FORMAT),
                LocalDateTime.parse(parts[5].trim(), Detective.DATE_FORMAT));
        if (!parts[3].isBlank()) {
            for (String name : parts[3].split(",")) {
                Achievement achievement = Achievement.fromNameOrNull(name);
                if (achievement != null) {
                    detective.addAchievement(achievement);
                }
            }
        }
        return detective;
    }

    /**
     * Writes all profiles (atomic replacement).
     *
     * @throws IOException if the file cannot be written
     */
    public void saveAll(Collection<Detective> players) throws IOException {
        List<String> lines = new ArrayList<>(HEADER);
        for (Detective detective : players) {
            lines.addAll(detective.toRecordLines());
        }
        store.writeAtomically(file, lines);
    }
}

// ======================================================================
// persistence/ProgressRepository.java
// ======================================================================
/**
 * ProgressRepository - saves and restores investigations in progress.txt.
 *
 * <p>Several player profiles can have a saved game at the same time, so the file holds one
 * block per player:</p>
 * <pre>
 * [SAVE]
 * player=DetectivePro
 * caseId=CASE02
 * ... (see InvestigationState for every key)
 * checksum=1234567890
 * [END]
 * </pre>
 *
 * <p><b>Corruption protection:</b> each block ends with a CRC32 checksum of its lines. When a
 * block is loaded the checksum is recalculated; if it differs, or a value cannot be parsed
 * (NumberFormatException, missing key, bad date ...), the file is first backed up to
 * {@code progress.txt.bak}, the damaged block is removed, and a
 * {@link CorruptedSaveException} is thrown so the UI can explain the problem to the player.</p>
 */
class ProgressRepository {

    private static final Logger LOG = Logger.getLogger(ProgressRepository.class.getName());

    static final List<String> HEADER = List.of(
            "# Detective Crime Investigation Game - saved investigations",
            "# One [SAVE] ... [END] block per player. The checksum protects against corruption.");

    private static final String BLOCK_START = "[SAVE]";
    private static final String BLOCK_END = "[END]";

    private final Path file;
    private final TextFileStore store;

    public ProgressRepository(Path file, TextFileStore store) {
        this.file = file;
        this.store = store;
    }

    /** Raw block of lines belonging to one player. */
    private static final class Block {
        private final List<String> lines = new ArrayList<>();
        private String player = "";
    }

    /** Splits the file into blocks. Lines outside blocks are ignored. */
    private List<Block> readBlocks() throws IOException {
        List<Block> blocks = new ArrayList<>();
        Block current = null;
        for (String line : store.readDataLines(file)) {
            if (line.equals(BLOCK_START)) {
                current = new Block();
            } else if (line.equals(BLOCK_END)) {
                if (current != null) {
                    blocks.add(current);
                }
                current = null;
            } else if (current != null) {
                current.lines.add(line);
                if (line.startsWith("player=")) {
                    current.player = line.substring("player=".length()).trim();
                }
            }
        }
        if (current != null) {
            // A block without [END] is kept so that load() can report it as corrupted.
            blocks.add(current);
        }
        return blocks;
    }

    private void writeBlocks(List<Block> blocks) throws IOException {
        List<String> lines = new ArrayList<>(HEADER);
        for (Block block : blocks) {
            lines.add(BLOCK_START);
            lines.addAll(block.lines);
            lines.add(BLOCK_END);
        }
        store.writeAtomically(file, lines);
    }

    /** Calculates the checksum of the data lines of a block. */
    static long checksumOf(List<String> dataLines) {
        CRC32 crc = new CRC32();
        crc.update(String.join("\n", dataLines).getBytes(StandardCharsets.UTF_8));
        return crc.getValue();
    }

    /**
     * Saves (or replaces) the investigation of the state's player.
     *
     * @throws IOException if the file cannot be written
     */
    public void save(InvestigationState state) throws IOException {
        List<Block> blocks = readBlocks();
        blocks.removeIf(block -> block.player.equalsIgnoreCase(state.getPlayerName()));
        Block block = new Block();
        block.player = state.getPlayerName();
        List<String> data = state.toRecordLines();
        block.lines.addAll(data);
        block.lines.add("checksum=" + checksumOf(data));
        blocks.add(block);
        writeBlocks(blocks);
    }

    /**
     * Loads the saved investigation of a player.
     *
     * @return the saved state or an empty Optional if this player has no save
     * @throws IOException             if the file cannot be read
     * @throws CorruptedSaveException  if the save exists but is damaged
     */
    public Optional<InvestigationState> load(String player) throws IOException, CorruptedSaveException {
        List<Block> blocks = readBlocks();
        for (Block block : blocks) {
            if (!block.player.equalsIgnoreCase(player)) {
                continue;
            }
            try {
                return Optional.of(parseBlock(block));
            } catch (IllegalArgumentException | DateTimeParseException e) {
                Path backup = store.backup(file);
                blocks.remove(block);
                writeBlocks(blocks);
                LOG.warning("Corrupted save for " + player + " removed; backup at " + backup + ": " + e.getMessage());
                throw new CorruptedSaveException("Corrupted save block for " + player + ": " + e.getMessage(), e);
            }
        }
        return Optional.empty();
    }

    /** Validates the checksum and converts a block into an InvestigationState. */
    private InvestigationState parseBlock(Block block) {
        Map<String, String> values = new HashMap<>();
        List<String> dataLines = new ArrayList<>();
        String checksum = null;
        for (String line : block.lines) {
            int equals = line.indexOf('=');
            if (equals <= 0) {
                throw new IllegalArgumentException("Malformed line: " + line);
            }
            String key = line.substring(0, equals).trim();
            String value = line.substring(equals + 1);
            if (key.equals("checksum")) {
                checksum = value.trim();
            } else {
                values.put(key, value);
                dataLines.add(line);
            }
        }
        if (checksum == null) {
            throw new IllegalArgumentException("Checksum missing");
        }
        // Long.parseLong may throw NumberFormatException (an IllegalArgumentException).
        if (Long.parseLong(checksum) != checksumOf(dataLines)) {
            throw new IllegalArgumentException("Checksum mismatch - the save was modified or damaged");
        }
        return InvestigationState.fromValues(values);
    }

    /**
     * @return {@code true} if a block exists for the player (the block is not validated here)
     */
    public boolean hasSave(String player) {
        try {
            return readBlocks().stream().anyMatch(block -> block.player.equalsIgnoreCase(player));
        } catch (IOException e) {
            LOG.warning("Could not read progress.txt: " + e.getMessage());
            return false;
        }
    }

    /**
     * Deletes the saved investigation of a player.
     *
     * @return {@code true} if a save was removed
     */
    public boolean delete(String player) throws IOException {
        List<Block> blocks = readBlocks();
        boolean removed = blocks.removeIf(block -> block.player.equalsIgnoreCase(player));
        if (removed) {
            writeBlocks(blocks);
        }
        return removed;
    }

    /** Creates progress.txt with its header if it does not exist. */
    public void ensureFile() throws IOException {
        store.createIfMissing(file, HEADER);
    }
}

// ======================================================================
// persistence/SettingsRepository.java
// ======================================================================
/**
 * SettingsRepository - reads and writes settings.txt (key=value lines).
 *
 * <p>Each value is read on its own: if one entry is damaged (for example
 * {@code musicVolume=loud}), only that entry falls back to its default value and a warning is
 * logged. The rest of the player's preferences are kept.</p>
 */
class SettingsRepository {

    private static final Logger LOG = Logger.getLogger(SettingsRepository.class.getName());

    static final List<String> HEADER = List.of(
            "# Detective Crime Investigation Game - settings",
            "# Volumes are between 0.00 and 1.00. difficulty: RELAXED/NORMAL/HARD. theme: MIDNIGHT/NOIR");

    private final Path file;
    private final TextFileStore store;

    public SettingsRepository(Path file, TextFileStore store) {
        this.file = file;
        this.store = store;
    }

    /**
     * Loads the settings; creates the file with defaults if it does not exist.
     *
     * @throws IOException if the file cannot be read or created
     */
    public GameSettings load() throws IOException {
        GameSettings settings = new GameSettings();
        if (!Files.exists(file)) {
            save(settings);
            return settings;
        }
        for (String line : store.readDataLines(file)) {
            int equals = line.indexOf('=');
            if (equals <= 0) {
                LOG.warning("Ignoring malformed settings line: " + line);
                continue;
            }
            String key = line.substring(0, equals).trim();
            String value = line.substring(equals + 1).trim();
            try {
                apply(settings, key, value);
            } catch (IllegalArgumentException e) {
                // Covers NumberFormatException as well. The default value is kept.
                LOG.warning("Invalid value for setting '" + key + "' (" + value + "), using default. " + e.getMessage());
            }
        }
        return settings;
    }

    private void apply(GameSettings settings, String key, String value) {
        switch (key) {
            case "musicVolume":
                settings.setMusicVolume(Double.parseDouble(value));
                break;
            case "sfxVolume":
                settings.setSfxVolume(Double.parseDouble(value));
                break;
            case "fullScreen":
                settings.setFullScreen(Boolean.parseBoolean(value));
                break;
            case "difficulty":
                settings.setDifficulty(GameDifficulty.fromText(value));
                break;
            case "theme":
                settings.setTheme(Theme.fromText(value));
                break;
            case "currentPlayer":
                settings.setCurrentPlayer(value);
                break;
            default:
                LOG.info("Unknown setting ignored: " + key);
        }
    }

    /** Writes the settings (atomic replacement). */
    public void save(GameSettings settings) throws IOException {
        List<String> lines = new ArrayList<>(HEADER);
        lines.addAll(settings.toRecordLines());
        store.writeAtomically(file, lines);
    }
}

// ======================================================================
// persistence/TextFileStore.java
// ======================================================================
/**
 * TextFileStore - low-level, reusable file handling used by all repositories.
 *
 * <p><b>File handling process</b></p>
 * <ol>
 *     <li><b>Reading</b> uses {@link BufferedReader} from {@link Files#newBufferedReader}. A
 *         missing file is not an error: it simply means "no data yet" and an empty list is
 *         returned.</li>
 *     <li><b>Writing</b> is done safely: the lines are first written with a
 *         {@link BufferedWriter} into a temporary file in the same folder. Only when that file is
 *         complete is it moved over the real file with {@link StandardCopyOption#ATOMIC_MOVE}.
 *         If the game crashes or the power fails in the middle of a save, the old file is still
 *         intact - a save file is never left half-written.</li>
 *     <li>If the file system does not support atomic moves, a normal replacing move is used
 *         as a fallback.</li>
 * </ol>
 *
 * <p><b>Exception handling:</b> methods declare {@link IOException}; the repositories either
 * pass it on to the UI (which shows a dialog) or log it. Temporary files are always cleaned up
 * in a {@code finally} block.</p>
 */
class TextFileStore {

    /**
     * Reads every line of a text file.
     *
     * @param file the file to read
     * @return all lines, or an empty list if the file does not exist
     * @throws IOException if the file exists but cannot be read
     */
    public List<String> readAllLines(Path file) throws IOException {
        List<String> lines = new ArrayList<>();
        if (!Files.exists(file)) {
            return lines;
        }
        try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String line;
            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }
        }
        return lines;
    }

    /**
     * Reads only the meaningful lines: blank lines and comment lines starting with "#" are
     * skipped.
     */
    public List<String> readDataLines(Path file) throws IOException {
        List<String> data = new ArrayList<>();
        for (String line : readAllLines(file)) {
            String trimmed = line.trim();
            if (!trimmed.isEmpty() && !trimmed.startsWith("#")) {
                data.add(trimmed);
            }
        }
        return data;
    }

    /**
     * Writes the lines safely using a temporary file and an atomic replacement.
     *
     * @param file  destination file
     * @param lines content to write
     * @throws IOException if writing fails; the original file is left untouched in that case
     */
    public void writeAtomically(Path file, List<String> lines) throws IOException {
        Path folder = file.toAbsolutePath().getParent();
        Files.createDirectories(folder);
        Path temp = Files.createTempFile(folder, file.getFileName().toString(), ".tmp");
        boolean moved = false;
        try {
            try (BufferedWriter writer = Files.newBufferedWriter(temp, StandardCharsets.UTF_8)) {
                for (String line : lines) {
                    writer.write(line);
                    writer.newLine();
                }
            }
            try {
                Files.move(temp, file, StandardCopyOption.ATOMIC_MOVE, StandardCopyOption.REPLACE_EXISTING);
            } catch (AtomicMoveNotSupportedException notSupported) {
                // Fallback for file systems without atomic rename support.
                Files.move(temp, file, StandardCopyOption.REPLACE_EXISTING);
            }
            moved = true;
        } finally {
            if (!moved) {
                Files.deleteIfExists(temp);
            }
        }
    }

    /**
     * Creates the file with the given header lines if it does not exist yet.
     *
     * @return {@code true} if the file had to be created
     */
    public boolean createIfMissing(Path file, List<String> headerLines) throws IOException {
        if (Files.exists(file)) {
            return false;
        }
        writeAtomically(file, headerLines);
        return true;
    }

    /**
     * Copies a (possibly damaged) file to "name.bak" so its content is never lost.
     *
     * @return the backup path
     */
    public Path backup(Path file) throws IOException {
        Path backup = file.resolveSibling(file.getFileName() + ".bak");
        if (Files.exists(file)) {
            Files.copy(file, backup, StandardCopyOption.REPLACE_EXISTING);
        }
        return backup;
    }
}

// ======================================================================
// util/AudioManager.java
// ======================================================================
/**
 * AudioManager - background music and sound effects (singleton), built on
 * {@code javax.sound.sampled}, which is part of the standard JDK (no extra library needed).
 *
 * <p><b>Exception handling:</b> sound is optional. If a file is missing or the computer has no
 * audio device, the problem is logged and the game simply continues in silence.</p>
 */
final class AudioManager {

    private static final Logger LOG = GameLogger.get(AudioManager.class);

    /** Every sound effect and its file in /sounds. */
    public enum Sfx {
        CLICK("click.wav"), HOVER("hover.wav"), COLLECT("collect.wav"), ANALYZE("analyze.wav"),
        CONNECT("connect.wav"), WRONG("wrong.wav"), SUCCESS("success.wav"), FAIL("fail.wav"), PAGE("page.wav");

        private final String file;

        Sfx(String file) {
            this.file = file;
        }
    }

    /** A decoded sound kept in memory so it can be replayed instantly. */
    private static final class Sound {
        private final AudioFormat format;
        private final byte[] data;

        private Sound(AudioFormat format, byte[] data) {
            this.format = format;
            this.data = data;
        }
    }

    private static final AudioManager INSTANCE = new AudioManager();

    private final Map<Sfx, Sound> sounds = new EnumMap<>(Sfx.class);
    private Clip music;
    private double musicVolume = 0.5;
    private double sfxVolume = 0.8;
    private boolean initialised;
    private boolean available = true;

    private AudioManager() {
    }

    public static AudioManager get() {
        return INSTANCE;
    }

    /** Loads all sounds and starts the background music. Safe to call without an audio device. */
    public void init(double musicVolume, double sfxVolume) {
        this.musicVolume = musicVolume;
        this.sfxVolume = sfxVolume;
        if (initialised) {
            return;
        }
        initialised = true;
        for (Sfx sfx : Sfx.values()) {
            URL url = Assets.url("/sounds/" + sfx.file);
            if (url == null) {
                LOG.warning("Missing sound " + sfx.file + " - effect disabled");
                continue;
            }
            try (InputStream raw = url.openStream();
                 AudioInputStream in = AudioSystem.getAudioInputStream(new BufferedInputStream(raw))) {
                sounds.put(sfx, new Sound(in.getFormat(), in.readAllBytes()));
            } catch (Exception e) {
                LOG.log(Level.WARNING, "Sound effect " + sfx.file + " could not be loaded", e);
            }
        }
        startMusic();
    }

    private void startMusic() {
        URL url = Assets.url("/sounds/music_noir.wav");
        if (url == null) {
            LOG.warning("Background music missing - continuing without music");
            return;
        }
        try (InputStream raw = url.openStream();
             AudioInputStream in = AudioSystem.getAudioInputStream(new BufferedInputStream(raw))) {
            Clip clip = AudioSystem.getClip();
            clip.open(in);
            music = clip;
            applyVolume(clip, musicVolume);
            clip.loop(Clip.LOOP_CONTINUOUSLY);
        } catch (Exception e) {
            // No sound card, unsupported format, etc. The game stays playable without music.
            available = false;
            LOG.log(Level.WARNING, "Background music could not be started (" + e.getClass().getSimpleName() + ")");
            music = null;
        }
    }

    /** Plays a short effect. Does nothing if audio is unavailable or the effects are muted. */
    public void play(Sfx sfx) {
        Sound sound = sounds.get(sfx);
        if (sound == null || sfxVolume <= 0 || !available) {
            return;
        }
        try {
            Clip clip = AudioSystem.getClip();
            clip.open(new AudioInputStream(new ByteArrayInputStream(sound.data), sound.format,
                    sound.data.length / sound.format.getFrameSize()));
            applyVolume(clip, sfx == Sfx.HOVER ? sfxVolume * 0.5 : sfxVolume);
            clip.addLineListener(event -> {
                if (event.getType() == LineEvent.Type.STOP) {
                    clip.close();
                }
            });
            clip.start();
        } catch (Exception e) {
            available = false;      // do not keep failing on every click
            LOG.log(Level.WARNING, "Sound effects disabled (" + e.getClass().getSimpleName() + ")");
        }
    }

    private static void applyVolume(Clip clip, double volume) {
        try {
            if (clip.isControlSupported(FloatControl.Type.MASTER_GAIN)) {
                FloatControl gain = (FloatControl) clip.getControl(FloatControl.Type.MASTER_GAIN);
                float db = volume <= 0.0001 ? gain.getMinimum() : (float) (20.0 * Math.log10(volume));
                gain.setValue(Math.max(gain.getMinimum(), Math.min(gain.getMaximum(), db)));
            }
        } catch (RuntimeException e) {
            LOG.fine("Volume control unavailable: " + e.getMessage());
        }
    }

    public void setMusicVolume(double volume) {
        this.musicVolume = volume;
        if (music != null) {
            applyVolume(music, volume);
        }
    }

    public void setSfxVolume(double volume) {
        this.sfxVolume = volume;
    }

    public double getMusicVolume() {
        return musicVolume;
    }

    public double getSfxVolume() {
        return sfxVolume;
    }

    /** Stops the music and releases the audio line. */
    public void shutdown() {
        if (music != null) {
            music.stop();
            music.close();
            music = null;
        }
    }
}

// ======================================================================
// util/GameLogger.java
// ======================================================================
/**
 * GameLogger - configures {@code java.util.logging} for the whole application.
 *
 * <p>Technical error details are written to {@code data/logs/game.log} (and the console),
 * while the player only sees a friendly dialog. This is how the game avoids both crashing
 * and silently swallowing exceptions: every caught exception is logged here.</p>
 */
final class GameLogger {

    private static final Logger ROOT = Logger.getLogger("com.detective");
    private static boolean configured;

    private GameLogger() {
    }

    /**
     * Sets up console and file logging. Safe to call more than once.
     *
     * @param logFile location of the log file
     */
    public static synchronized void configure(Path logFile) {
        if (configured) {
            return;
        }
        configured = true;
        System.setProperty("java.util.logging.SimpleFormatter.format", "%1$tF %1$tT [%4$s] %3$s - %5$s%6$s%n");
        ROOT.setUseParentHandlers(false);
        ROOT.setLevel(Level.INFO);
        ConsoleHandler console = new ConsoleHandler();
        console.setFormatter(new SimpleFormatter());
        ROOT.addHandler(console);
        try {
            Files.createDirectories(logFile.getParent());
            FileHandler file = new FileHandler(logFile.toString(), 512 * 1024, 2, true);
            file.setFormatter(new SimpleFormatter());
            ROOT.addHandler(file);
        } catch (IOException e) {
            ROOT.log(Level.WARNING, "File logging disabled: " + e.getMessage(), e);
        }
    }

    /** @return a logger for the given class */
    public static Logger get(Class<?> type) {
        return Logger.getLogger(type.getName());
    }
}

// ======================================================================
// util/InvestigationClock.java
// ======================================================================
/**
 * InvestigationClock - counts the time spent investigating, once per second.
 *
 * <p>The clock only runs on investigation screens (the {@link Navigator} starts and stops it).
 * Every minute the investigation is auto-saved to progress.txt. Screens that show the time
 * register a listener and are told the new number of seconds on every tick.</p>
 */
final class InvestigationClock {

    private static final Logger LOG = GameLogger.get(InvestigationClock.class);
    private static final int AUTOSAVE_SECONDS = 60;

    private static final List<LongConsumer> LISTENERS = new CopyOnWriteArrayList<>();
    private static long elapsed;
    private static Timer timer;

    private InvestigationClock() {
    }

    /** Starts (or resumes) the clock for the current investigation. */
    public static void start() {
        Optional<InvestigationService> session = GameContext.get().getSession();
        if (session.isEmpty()) {
            return;
        }
        elapsed = session.get().getState().getElapsedSeconds();
        if (timer == null) {
            timer = new Timer(1000, e -> tick());
            timer.setRepeats(true);
        }
        timer.start();
    }

    public static void stop() {
        if (timer != null) {
            timer.stop();
        }
    }

    private static void tick() {
        GameContext.get().getSession().ifPresent(session -> {
            if (session.isClosed()) {
                return;
            }
            session.tick(1);
            elapsed = session.getState().getElapsedSeconds();
            for (LongConsumer listener : LISTENERS) {
                listener.accept(elapsed);
            }
            if (elapsed % AUTOSAVE_SECONDS == 0) {
                try {
                    GameContext.get().saveCurrentGame();
                } catch (IOException e) {
                    LOG.log(Level.WARNING, "Auto-save failed", e);
                }
            }
        });
    }

    /** @return seconds of the current investigation (as of the last tick) */
    public static long getElapsed() {
        return GameContext.get().getSession().map(s -> s.getState().getElapsedSeconds()).orElse(elapsed);
    }

    public static void addListener(LongConsumer listener) {
        LISTENERS.add(listener);
    }

    public static void removeListener(LongConsumer listener) {
        LISTENERS.remove(listener);
    }

    /** Formats seconds as mm:ss (or h:mm:ss). */
    public static String format(long seconds) {
        long h = seconds / 3600;
        long m = (seconds % 3600) / 60;
        long s = seconds % 60;
        return h > 0 ? String.format("%d:%02d:%02d", h, m, s) : String.format("%02d:%02d", m, s);
    }
}

// ======================================================================
// util/ResourceLoader.java
// ======================================================================
/**
 * ResourceLoader - loads packaged resources (images, sounds, case files) from the classpath.
 *
 * <p><b>Graceful fallback:</b> images are optional. If an image is missing or cannot be
 * decoded, a warning is logged and a neutral placeholder image is returned so the screen still
 * works. Other resources are mandatory, so a missing one raises a
 * {@link ResourceLoadException} that is reported to the player.</p>
 *
 * <p>Loaded images are cached, so each picture is decoded only once.</p>
 */
final class ResourceLoader {

    private static final Logger LOG = GameLogger.get(ResourceLoader.class);
    private static final Map<String, BufferedImage> CACHE = new HashMap<>();
    private static BufferedImage placeholder;

    private ResourceLoader() {
    }

    /**
     * @param path classpath path such as "/images/evidence/case01_E01.jpg"
     * @return the image, or a placeholder if it is missing
     */
    public static synchronized BufferedImage image(String path) {
        if (path == null || path.isBlank()) {
            return placeholder();
        }
        BufferedImage cached = CACHE.get(path);
        if (cached != null) {
            return cached;
        }
        URL url = Assets.url(path);
        if (url == null) {
            LOG.warning("Missing image resource " + path + " - using placeholder");
            return placeholder();
        }
        try (InputStream in = url.openStream()) {
            BufferedImage decoded = ImageIO.read(in);
            if (decoded == null) {
                LOG.warning("Could not decode image " + path + " - using placeholder");
                return placeholder();
            }
            BufferedImage image = toArgb(decoded);
            CACHE.put(path, image);
            return image;
        } catch (IOException | RuntimeException e) {
            LOG.warning("Could not read image " + path + ": " + e);
            return placeholder();
        }
    }

    /** Converts to a screen-friendly ARGB image so painting is fast. */
    private static BufferedImage toArgb(BufferedImage source) {
        if (source.getType() == BufferedImage.TYPE_INT_ARGB) {
            return source;
        }
        BufferedImage copy = new BufferedImage(source.getWidth(), source.getHeight(), BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = copy.createGraphics();
        g.drawImage(source, 0, 0, null);
        g.dispose();
        return copy;
    }

    /**
     * Returns the URL of a mandatory resource.
     *
     * @throws ResourceLoadException if the resource is not packaged
     */
    public static URL url(String path) {
        URL url = Assets.url(path);
        if (url == null) {
            throw new ResourceLoadException("Missing game resource: " + path);
        }
        return url;
    }

    /** @return {@code true} if the resource exists */
    public static boolean exists(String path) {
        return path != null && Assets.url(path) != null;
    }

    /** Dark placeholder with a gold frame, generated in memory. */
    private static synchronized BufferedImage placeholder() {
        if (placeholder == null) {
            int w = 320;
            int h = 240;
            BufferedImage image = new BufferedImage(w, h, BufferedImage.TYPE_INT_ARGB);
            Graphics2D g = image.createGraphics();
            g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
            g.setPaint(new GradientPaint(0, 0, new Color(0x101820), 0, h, new Color(0x202A34)));
            g.fillRect(0, 0, w, h);
            g.setColor(new Color(0x2a3440));
            g.drawLine(0, 0, w, h);
            g.drawLine(w, 0, 0, h);
            g.setColor(new Color(0xC6A56C));
            g.fillRect(0, 0, w, 4);
            g.fillRect(0, h - 4, w, 4);
            g.fillRect(0, 0, 4, h);
            g.fillRect(w - 4, 0, 4, h);
            g.dispose();
            placeholder = image;
        }
        return placeholder;
    }
}

// ======================================================================
// util/Screen.java
// ======================================================================
/**
 * Screen - every screen of the game.
 *
 * <p>{@code investigation} marks the screens during which the investigation clock runs.</p>
 */
enum Screen {
    SPLASH(false),
    MAIN_MENU(false),
    CASE_SELECTION(false),
    CASE_FILES(false),
    CRIME_SCENE(true),
    INTERROGATION(true),
    EVIDENCE_BOARD(true),
    VERDICT(true),
    CASE_SOLVED(false),
    CASE_FAILED(false),
    LEADERBOARD(false),
    SETTINGS(false),
    CONTINUE_GAME(false);

    private final boolean investigation;

    Screen(boolean investigation) {
        this.investigation = investigation;
    }

    public boolean isInvestigation() {
        return investigation;
    }
}

// ======================================================================
// util/ScreenController.java
// ======================================================================
/**
 * ScreenController - optional life-cycle hooks for screen controllers.
 *
 * <p>The {@link Navigator} calls {@link #onShow()} after a screen becomes visible and
 * {@link #onHide()} before it is replaced, so screens can start and stop animations.</p>
 */
interface ScreenController {

    /** Called after the screen has been placed on the stage. */
    default void onShow() {
    }

    /** Called before the screen is removed. */
    default void onHide() {
    }
}

// ======================================================================
// service/CaseDataLoader.java
// ======================================================================
/**
 * CaseDataLoader - reads the three mysteries from the text files in {@code resources/case-data}.
 *
 * <p>Keeping the stories in data files (instead of Java code) means the logic is not
 * hard-coded: the same engine plays every case, and each case defines its own suspects,
 * evidence, valid connections and solution.</p>
 *
 * <p><b>Parsing process</b></p>
 * <ol>
 *     <li>{@code cases.index} lists the case files in play order.</li>
 *     <li>Each file is read line by line with a {@link BufferedReader}. A line in brackets
 *         ({@code [SUSPECT]}) starts a new section; other lines are {@code key=value}.</li>
 *     <li>When a section ends it is converted into a model object.</li>
 *     <li>Finally {@link #validate(CrimeCase)} checks that the mystery is internally consistent
 *         (the culprit exists, every connection points to a real item, etc.).</li>
 * </ol>
 *
 * <p><b>Exception handling:</b> these files are part of the game itself, so a missing or broken
 * file is a packaging error. It is reported as a {@link ResourceLoadException} with the file
 * name and line number to make the problem easy to find.</p>
 */
class CaseDataLoader {

    public static final String CASE_FOLDER = "/case-data/";
    public static final String INDEX_FILE = CASE_FOLDER + "cases.index";

    /** One [SECTION] with its key/value pairs (keys may repeat, e.g. "entry"). */
    private static final class Section {
        private final String name;
        private final int line;
        private final Map<String, List<String>> values = new LinkedHashMap<>();

        private Section(String name, int line) {
            this.name = name;
            this.line = line;
        }

        private void put(String key, String value) {
            values.computeIfAbsent(key, k -> new ArrayList<>()).add(value);
        }

        private String get(String key) {
            List<String> list = values.get(key);
            return list == null || list.isEmpty() ? "" : list.get(0);
        }

        private String require(String key, String file) {
            String value = get(key);
            if (value.isBlank()) {
                throw new ResourceLoadException(file + " line " + line + ": [" + name + "] is missing '" + key + "'");
            }
            return value;
        }

        private List<String> all(String key) {
            return values.getOrDefault(key, List.of());
        }
    }

    /**
     * Loads every case listed in the index file.
     *
     * @return the cases in play order
     * @throws ResourceLoadException if a file is missing or invalid
     */
    public List<CrimeCase> loadAll() {
        List<CrimeCase> cases = new ArrayList<>();
        for (String fileName : readIndex()) {
            cases.add(loadCase(CASE_FOLDER + fileName));
        }
        if (cases.isEmpty()) {
            throw new ResourceLoadException("No cases are listed in " + INDEX_FILE);
        }
        return cases;
    }

    private List<String> readIndex() {
        List<String> files = new ArrayList<>();
        try (BufferedReader reader = open(INDEX_FILE)) {
            String line;
            while ((line = reader.readLine()) != null) {
                String trimmed = line.trim();
                if (!trimmed.isEmpty() && !trimmed.startsWith("#")) {
                    files.add(trimmed);
                }
            }
        } catch (IOException e) {
            throw new ResourceLoadException("Could not read " + INDEX_FILE, e);
        }
        return files;
    }

    private BufferedReader open(String resource) {
        InputStream stream = Assets.stream(resource);
        if (stream == null) {
            throw new ResourceLoadException("Missing game resource: " + resource);
        }
        return new BufferedReader(new InputStreamReader(stream, StandardCharsets.UTF_8));
    }

    /**
     * Loads and validates one case file.
     *
     * @param resource classpath location such as "/case-data/case01.txt"
     */
    public CrimeCase loadCase(String resource) {
        try (BufferedReader reader = open(resource)) {
            CrimeCase crimeCase = parse(resource, readSections(resource, reader));
            validate(crimeCase);
            return crimeCase;
        } catch (IOException e) {
            throw new ResourceLoadException("Could not read " + resource, e);
        } catch (IllegalArgumentException e) {
            throw new ResourceLoadException("Invalid data in " + resource + ": " + e.getMessage(), e);
        }
    }

    private List<Section> readSections(String file, BufferedReader reader) throws IOException {
        List<Section> sections = new ArrayList<>();
        Section current = null;
        String line;
        int number = 0;
        while ((line = reader.readLine()) != null) {
            number++;
            String trimmed = line.trim();
            if (trimmed.isEmpty() || trimmed.startsWith("#")) {
                continue;
            }
            if (trimmed.startsWith("[") && trimmed.endsWith("]")) {
                current = new Section(trimmed.substring(1, trimmed.length() - 1).toUpperCase(), number);
                sections.add(current);
                continue;
            }
            int equals = trimmed.indexOf('=');
            if (current == null || equals <= 0) {
                throw new ResourceLoadException(file + " line " + number + ": expected key=value inside a section");
            }
            String value = trimmed.substring(equals + 1).trim().replace("\\n", "\n");
            current.put(trimmed.substring(0, equals).trim(), value);
        }
        return sections;
    }

    private CrimeCase parse(String file, List<Section> sections) {
        Section header = sections.stream().filter(s -> s.name.equals("CASE")).findFirst()
                .orElseThrow(() -> new ResourceLoadException(file + ": [CASE] section missing"));

        CrimeCase crimeCase = new CrimeCase(
                header.require("id", file),
                Integer.parseInt(header.require("number", file)),
                header.require("title", file),
                Difficulty.parse(header.require("difficulty", file)),
                header.require("location", file),
                header.get("scene"),
                header.get("victim"),
                header.require("summary", file),
                header.require("briefing", file),
                header.get("cover"),
                header.get("sceneImage"),
                splitList(header.get("objectives"), ";"));

        List<Section> dialogues = new ArrayList<>();
        Section solution = null;
        for (Section section : sections) {
            switch (section.name) {
                case "CASE":
                    break;
                case "SUSPECT":
                    crimeCase.addSuspect(new Suspect(section.require("id", file), section.require("name", file),
                            section.get("portrait"), section.get("occupation"), section.get("relationship"),
                            section.get("statement"), section.get("alibi"), section.get("exoneration")));
                    break;
                case "DIALOGUE":
                    dialogues.add(section);
                    break;
                case "EVIDENCE":
                    crimeCase.addEvidence(buildEvidence(section, file));
                    break;
                case "CONNECTION":
                    crimeCase.addConnection(new ClueConnection(section.require("a", file),
                            section.require("b", file), section.require("deduction", file)));
                    break;
                case "TIMELINE":
                    for (String entry : section.all("entry")) {
                        crimeCase.addTimelineEntry(entry);
                    }
                    break;
                case "SOLUTION":
                    solution = section;
                    break;
                default:
                    throw new ResourceLoadException(file + " line " + section.line + ": unknown section [" + section.name + "]");
            }
        }

        // Dialogue is attached after all suspects are known (sections may appear in any order).
        for (Section section : dialogues) {
            String suspectId = section.require("suspect", file);
            Suspect suspect = crimeCase.findSuspect(suspectId).orElseThrow(() -> new ResourceLoadException(
                    file + " line " + section.line + ": dialogue refers to unknown suspect " + suspectId));
            suspect.addDialogue(new DialogueOption(section.require("id", file), suspectId,
                    section.require("question", file), section.require("answer", file), section.get("requires")));
        }

        if (solution == null) {
            throw new ResourceLoadException(file + ": [SOLUTION] section missing");
        }
        Set<String> proving = new LinkedHashSet<>(splitList(solution.require("proving", file), ","));
        crimeCase.setSolution(solution.require("culprit", file), proving, solution.get("motive"),
                solution.get("explanation"), solution.get("endingPerfect"), solution.get("endingStandard"),
                solution.get("endingFailed"));
        return crimeCase;
    }

    private Evidence buildEvidence(Section section, String file) {
        return new Evidence.Builder()
                .id(section.require("id", file))
                .name(section.require("name", file))
                .description(section.get("description"))
                .location(section.get("location"))
                .imagePath(section.get("image"))
                .sceneObject(section.get("object"))
                .hotspot(Double.parseDouble(section.require("x", file)), Double.parseDouble(section.require("y", file)))
                .possibleConnections(splitList(section.get("connections"), ";"))
                .notes(section.get("notes"))
                .detail(section.get("detail"))
                .finding(section.require("finding", file))
                .build(EvidenceType.parse(section.require("type", file)));
    }

    private static List<String> splitList(String text, String separator) {
        List<String> result = new ArrayList<>();
        if (text == null || text.isBlank()) {
            return result;
        }
        Arrays.stream(text.split(java.util.regex.Pattern.quote(separator)))
                .map(String::trim).filter(s -> !s.isEmpty()).forEach(result::add);
        return result;
    }

    /**
     * Checks that the mystery is consistent and solvable.
     *
     * @throws IllegalArgumentException describing the first problem found
     */
    public void validate(CrimeCase crimeCase) {
        String id = crimeCase.getId();
        if (crimeCase.getSuspects().size() < 3) {
            throw new IllegalArgumentException(id + " needs at least three suspects");
        }
        if (crimeCase.getEvidence().size() != 5) {
            throw new IllegalArgumentException(id + " needs exactly five evidence items");
        }
        if (crimeCase.findSuspect(crimeCase.getCulpritId()).isEmpty()) {
            throw new IllegalArgumentException(id + ": culprit " + crimeCase.getCulpritId() + " is not a suspect");
        }
        if (crimeCase.getProvingEvidence().size() < 2) {
            throw new IllegalArgumentException(id + ": at least two proving evidence items are required");
        }
        for (String evidenceId : crimeCase.getProvingEvidence()) {
            if (crimeCase.findEvidence(evidenceId).isEmpty()) {
                throw new IllegalArgumentException(id + ": proving evidence " + evidenceId + " does not exist");
            }
        }
        for (ClueConnection connection : crimeCase.getConnections()) {
            if (!crimeCase.isBoardItem(connection.getEndpointA()) || !crimeCase.isBoardItem(connection.getEndpointB())) {
                throw new IllegalArgumentException(id + ": connection " + connection.getKey() + " uses an unknown item");
            }
        }
        for (Suspect suspect : crimeCase.getSuspects()) {
            if (suspect.getDialogue().size() < 3) {
                throw new IllegalArgumentException(id + ": " + suspect.getName() + " needs at least three questions");
            }
            for (DialogueOption option : suspect.getDialogue()) {
                if (option.isConfrontation() && crimeCase.findEvidence(option.getRequiredEvidenceId()).isEmpty()) {
                    throw new IllegalArgumentException(id + ": question " + option.getId() + " requires unknown evidence");
                }
            }
            if (!crimeCase.isCulprit(suspect.getId()) && suspect.getExonerationNote().isBlank()) {
                throw new IllegalArgumentException(id + ": innocent suspect " + suspect.getName() + " needs an exoneration note");
            }
        }
    }
}

// ======================================================================
// service/CaseRepository.java
// ======================================================================
/**
 * CaseRepository - in-memory catalogue of all loaded cases, ordered by case number.
 *
 * <p>Provides safe look-ups that throw {@link InvalidCaseException} for an unknown id
 * instead of returning {@code null}.</p>
 */
class CaseRepository {

    private final List<CrimeCase> cases;

    public CaseRepository(List<CrimeCase> cases) {
        if (cases == null || cases.isEmpty()) {
            throw new IllegalArgumentException("At least one case is required");
        }
        List<CrimeCase> sorted = new ArrayList<>(cases);
        sorted.sort(Comparator.comparingInt(CrimeCase::getNumber));
        this.cases = List.copyOf(sorted);
    }

    /** @return every case in play order */
    public List<CrimeCase> getAll() {
        return cases;
    }

    /**
     * @throws InvalidCaseException if the id is unknown
     */
    public CrimeCase getCase(String caseId) throws InvalidCaseException {
        return find(caseId).orElseThrow(() -> new InvalidCaseException(caseId));
    }

    public Optional<CrimeCase> find(String caseId) {
        return cases.stream().filter(c -> c.getId().equals(caseId)).findFirst();
    }

    /** @return the case that follows the given one, if any */
    public Optional<CrimeCase> next(String caseId) {
        for (int i = 0; i < cases.size() - 1; i++) {
            if (cases.get(i).getId().equals(caseId)) {
                return Optional.of(cases.get(i + 1));
            }
        }
        return Optional.empty();
    }

    /** @return the case that must be solved before the given one, if any */
    public Optional<CrimeCase> previous(String caseId) {
        for (int i = 1; i < cases.size(); i++) {
            if (cases.get(i).getId().equals(caseId)) {
                return Optional.of(cases.get(i - 1));
            }
        }
        return Optional.empty();
    }
}

// ======================================================================
// service/GameContext.java
// ======================================================================
/**
 * GameContext - the application's composition root and session holder.
 *
 * <p>It creates the repositories and services once at start-up, and remembers the session
 * state that several screens share: the selected player, the investigation being played and
 * the last verdict. Controllers obtain everything through {@link #get()}.</p>
 *
 * <p>The class has no UI dependency, which keeps it usable from the unit tests.</p>
 */
final class GameContext {

    private static GameContext instance;

    private final DataPaths paths;
    private final SettingsRepository settingsRepository;
    private final ProgressRepository progressRepository;
    private final CaseRepository caseRepository;
    private final PlayerService playerService;
    private final LeaderboardService leaderboardService;
    private final ScoreCalculator scoreCalculator = new ScoreCalculator();

    private GameSettings settings;
    private InvestigationService session;
    private VerdictResult lastVerdict;
    /** Case highlighted when the Case Files screen opens (e.g. from "View Case Summary"). */
    private String focusedCaseId;
    /** {@code true} right after a new case starts, so the crime scene shows the briefing. */
    private boolean briefingPending;

    private GameContext(DataPaths paths) throws IOException {
        this.paths = paths;
        paths.ensureDirectories();
        TextFileStore store = new TextFileStore();
        this.settingsRepository = new SettingsRepository(paths.settings(), store);
        this.progressRepository = new ProgressRepository(paths.progress(), store);
        this.caseRepository = new CaseRepository(new CaseDataLoader().loadAll());
        this.leaderboardService = new LeaderboardService(new LeaderboardRepository(paths.leaderboard(), store));
        this.playerService = new PlayerService(new PlayerRepository(paths.players(), store),
                new CaseStatusRepository(paths.cases(), store), leaderboardService, caseRepository);
        this.progressRepository.ensureFile();
        this.settings = settingsRepository.load();
        if (playerService.findPlayer(settings.getCurrentPlayer()).isEmpty()) {
            settings.setCurrentPlayer("");
        }
    }

    /**
     * Creates the single context. Called once by {@code DetectiveGame} (and by tests).
     *
     * @throws IOException if the data folder or files cannot be created/read
     */
    public static synchronized GameContext initialise(DataPaths paths) throws IOException {
        instance = new GameContext(paths);
        return instance;
    }

    /** @return the context created by {@link #initialise(DataPaths)} */
    public static GameContext get() {
        if (instance == null) {
            throw new IllegalStateException("GameContext has not been initialised");
        }
        return instance;
    }

    // ------------------------------------------------------------------ settings & players

    public GameSettings getSettings() {
        return settings;
    }

    /** Saves new settings to settings.txt and makes them current. */
    public void saveSettings(GameSettings newSettings) throws IOException {
        settingsRepository.save(newSettings);
        this.settings = newSettings;
    }

    public Optional<Detective> getCurrentPlayer() {
        return playerService.findPlayer(settings.getCurrentPlayer());
    }

    /**
     * Switches to an existing profile.
     *
     * @throws IllegalArgumentException if the profile does not exist
     */
    public void selectPlayer(String name) throws IOException {
        Detective detective = playerService.findPlayer(name)
                .orElseThrow(() -> new IllegalArgumentException("No detective called " + name));
        settings.setCurrentPlayer(detective.getName());
        settingsRepository.save(settings);
        session = null;
    }

    /** Creates a new profile and selects it. */
    public Detective createAndSelectPlayer(String name) throws IOException {
        Detective detective = playerService.createPlayer(name);
        selectPlayer(detective.getName());
        return detective;
    }

    private Detective requirePlayer() throws GameException {
        return getCurrentPlayer().orElseThrow(() -> new GameException("Please create or select a detective profile first."));
    }

    // ------------------------------------------------------------------ investigations

    /**
     * Starts a fresh investigation of a case.
     *
     * @throws InvalidCaseException                        for an unknown case
     * @throws CaseLockedException if the case is locked
     */
    public InvestigationService startNewCase(String caseId) throws GameException, IOException {
        Detective player = requirePlayer();
        CrimeCase crimeCase = caseRepository.getCase(caseId);
        playerService.ensurePlayable(player.getName(), crimeCase);
        session = new InvestigationService(crimeCase, new InvestigationState(player.getName(), caseId),
                settings.getDifficulty(), scoreCalculator, playerService);
        lastVerdict = null;
        briefingPending = true;
        saveCurrentGame();
        playerService.touch(player.getName());
        return session;
    }

    /** @return {@code true} if the current player has a saved investigation */
    public boolean hasSavedGame() {
        return getCurrentPlayer().map(p -> progressRepository.hasSave(p.getName())).orElse(false);
    }

    /**
     * Reads the saved investigation of the current player without starting it.
     *
     * @throws CorruptedSaveException if the save is damaged
     */
    public Optional<InvestigationState> peekSavedGame() throws GameException, IOException {
        Detective player = requirePlayer();
        return progressRepository.load(player.getName());
    }

    /**
     * Restores the saved investigation of the current player.
     *
     * @throws GameException if there is no save, it is corrupted, or it refers to an invalid case
     */
    public InvestigationService continueSavedGame() throws GameException, IOException {
        Detective player = requirePlayer();
        InvestigationState state = progressRepository.load(player.getName())
                .orElseThrow(() -> new GameException("There is no saved investigation to continue."));
        CrimeCase crimeCase;
        try {
            crimeCase = caseRepository.getCase(state.getCaseId());
            InvestigationService.validateRestoredState(crimeCase, state);
        } catch (GameException e) {
            progressRepository.delete(player.getName());
            throw e;
        }
        playerService.ensurePlayable(player.getName(), crimeCase);
        session = new InvestigationService(crimeCase, state, settings.getDifficulty(), scoreCalculator, playerService);
        lastVerdict = null;
        briefingPending = false;
        playerService.touch(player.getName());
        return session;
    }

    /**
     * Writes the current investigation to progress.txt.
     *
     * @throws IOException if the file cannot be written
     */
    public void saveCurrentGame() throws IOException {
        if (session != null && !session.isClosed()) {
            session.getState().touch();
            progressRepository.save(session.getState());
        }
    }

    /** Deletes the current player's saved investigation. */
    public boolean deleteSavedGame() throws IOException {
        Optional<Detective> player = getCurrentPlayer();
        if (player.isEmpty()) {
            return false;
        }
        if (session != null && !session.isClosed()) {
            session = null;
        }
        return progressRepository.delete(player.get().getName());
    }

    /**
     * Stores a verdict result. A closed case (solved or lost) removes the save; a wrong
     * accusation with attempts left keeps the investigation and saves the penalty.
     */
    public void recordVerdict(VerdictResult result) throws IOException {
        this.lastVerdict = result;
        if (session != null && session.isClosed()) {
            progressRepository.delete(session.getState().getPlayerName());
        } else {
            saveCurrentGame();
        }
    }

    /** Leaves the investigation screens (the save file stays on disk). */
    public void endSession() {
        session = null;
        briefingPending = false;
    }

    public Optional<InvestigationService> getSession() {
        return Optional.ofNullable(session);
    }

    /** @return {@code true} once after a new case was started (then resets) */
    public boolean consumeBriefing() {
        boolean pending = briefingPending;
        briefingPending = false;
        return pending;
    }

    public VerdictResult getLastVerdict() { return lastVerdict; }
    public String getFocusedCaseId() { return focusedCaseId; }
    public void setFocusedCaseId(String caseId) { this.focusedCaseId = caseId; }
    public DataPaths getPaths() { return paths; }
    public CaseRepository getCaseRepository() { return caseRepository; }
    public PlayerService getPlayerService() { return playerService; }
    public LeaderboardService getLeaderboardService() { return leaderboardService; }
    public ScoreCalculator getScoreCalculator() { return scoreCalculator; }
}

// ======================================================================
// service/InvestigationService.java
// ======================================================================
/**
 * InvestigationService - the rules of one investigation (one case being played).
 *
 * <p>The controllers never change the {@link InvestigationState} directly: every player action
 * goes through this service, which checks the rules and throws a meaningful exception when an
 * action is not allowed. This keeps the game logic in one testable class that does not depend
 * on the UI toolkit.</p>
 *
 * <p>Actions: collect evidence, analyse evidence, ask questions, connect clues on the board,
 * use hints and submit the final verdict.</p>
 */
class InvestigationService {

    /** A hint produced by {@link #useHint()}. */
    public static final class Hint {
        private final String text;
        private final String evidenceToHighlight;

        Hint(String text, String evidenceToHighlight) {
            this.text = text;
            this.evidenceToHighlight = evidenceToHighlight;
        }

        public String getText() { return text; }

        /** @return the id of the evidence hotspot to highlight, or {@code null} */
        public String getEvidenceToHighlight() { return evidenceToHighlight; }
    }

    private final CrimeCase crimeCase;
    private final InvestigationState state;
    private final GameDifficulty difficulty;
    private final ScoreCalculator calculator;
    private final PlayerService playerService;
    private boolean closed;

    public InvestigationService(CrimeCase crimeCase, InvestigationState state, GameDifficulty difficulty,
                                ScoreCalculator calculator, PlayerService playerService) {
        if (crimeCase == null || state == null || difficulty == null || calculator == null || playerService == null) {
            throw new IllegalArgumentException("Investigation dependencies must not be null");
        }
        if (!crimeCase.getId().equals(state.getCaseId())) {
            throw new IllegalArgumentException("State belongs to " + state.getCaseId() + ", not " + crimeCase.getId());
        }
        this.crimeCase = crimeCase;
        this.state = state;
        this.difficulty = difficulty;
        this.calculator = calculator;
        this.playerService = playerService;
    }

    /**
     * Checks that a state restored from progress.txt only refers to items of its case.
     *
     * @throws CorruptedSaveException if an id does not exist in the case
     */
    public static void validateRestoredState(CrimeCase crimeCase, InvestigationState state) throws CorruptedSaveException {
        List<String> problems = new ArrayList<>();
        for (String id : state.getCollectedEvidence()) {
            if (crimeCase.findEvidence(id).isEmpty()) {
                problems.add("unknown evidence " + id);
            }
        }
        for (String id : state.getAnalyzedEvidence()) {
            if (!state.isCollected(id)) {
                problems.add("analysed but not collected " + id);
            }
        }
        for (String id : state.getAskedQuestions()) {
            if (crimeCase.findDialogue(id).isEmpty()) {
                problems.add("unknown question " + id);
            }
        }
        for (String key : state.getFoundConnections()) {
            String[] parts = key.split("\\|");
            if (parts.length != 2 || crimeCase.findConnection(parts[0], parts[1]).isEmpty()) {
                problems.add("unknown connection " + key);
            }
        }
        if (!problems.isEmpty()) {
            throw new CorruptedSaveException("Save does not match " + crimeCase.getId() + ": " + problems, null);
        }
    }

    // ------------------------------------------------------------------ evidence

    private void ensureOpen() throws GameException {
        if (closed) {
            throw new GameException("This investigation is already closed.");
        }
    }

    /**
     * Looks up evidence of this case.
     *
     * @throws InvalidEvidenceException if the id does not belong to the case
     */
    public Evidence getEvidence(String evidenceId) throws InvalidEvidenceException {
        if (evidenceId == null) {
            throw new InvalidEvidenceException("No evidence selected.", "Evidence id is null");
        }
        return crimeCase.findEvidence(evidenceId).orElseThrow(() -> new InvalidEvidenceException(
                "That item is not part of this case.", "Unknown evidence " + evidenceId + " in " + crimeCase.getId()));
    }

    /**
     * Adds evidence to the inventory.
     *
     * @throws DuplicateEvidenceException if it is already in the inventory
     * @throws InvalidEvidenceException   if it does not belong to the case
     */
    public Evidence collect(String evidenceId) throws GameException {
        ensureOpen();
        Evidence evidence = getEvidence(evidenceId);
        if (!state.collect(evidenceId)) {
            throw new DuplicateEvidenceException(evidence.getName());
        }
        state.touch();
        return evidence;
    }

    /**
     * Sends collected evidence to the lab.
     *
     * @return the polymorphic analysis report of the evidence subclass
     * @throws InvalidEvidenceException if the evidence has not been collected
     */
    public String analyze(String evidenceId) throws GameException {
        ensureOpen();
        Evidence evidence = getEvidence(evidenceId);
        if (!state.isCollected(evidenceId)) {
            throw new InvalidEvidenceException("Add the " + evidence.getName() + " to your inventory before sending it to the lab.",
                    "Analyse of uncollected evidence " + evidenceId);
        }
        state.markAnalyzed(evidenceId);
        return evidence.analyze();
    }

    // ------------------------------------------------------------------ interrogation

    /**
     * @throws InvalidSuspectException if the suspect does not belong to the case
     */
    public Suspect getSuspect(String suspectId) throws InvalidSuspectException {
        if (suspectId == null) {
            throw new InvalidSuspectException("Please select a suspect first.", "Suspect id is null");
        }
        return crimeCase.findSuspect(suspectId).orElseThrow(() -> new InvalidSuspectException(
                "That person is not a suspect in this case.", "Unknown suspect " + suspectId));
    }

    /** @return the questions currently available for a suspect (locked ones are hidden) */
    public List<DialogueOption> getAvailableQuestions(String suspectId) throws InvalidSuspectException {
        List<DialogueOption> available = new ArrayList<>();
        for (DialogueOption option : getSuspect(suspectId).getDialogue()) {
            if (option.isUnlocked(state.getCollectedEvidence())) {
                available.add(option);
            }
        }
        return available;
    }

    /** @return how many questions for this suspect still need evidence */
    public int getLockedQuestionCount(String suspectId) throws InvalidSuspectException {
        return getSuspect(suspectId).getDialogue().size() - getAvailableQuestions(suspectId).size();
    }

    /**
     * Asks a question.
     *
     * @return the option with the suspect's answer
     * @throws InvalidEvidenceException if the question still needs evidence
     */
    public DialogueOption ask(String dialogueId) throws GameException {
        ensureOpen();
        DialogueOption option = crimeCase.findDialogue(dialogueId).orElseThrow(() ->
                new GameException("That question is not available.", "Unknown dialogue " + dialogueId));
        if (!option.isUnlocked(state.getCollectedEvidence())) {
            String needed = crimeCase.displayNameOf(option.getRequiredEvidenceId());
            throw new InvalidEvidenceException("You need the " + needed + " before you can ask that.",
                    "Locked dialogue " + dialogueId);
        }
        state.markAsked(dialogueId);
        state.touch();
        return option;
    }

    // ------------------------------------------------------------------ evidence board

    /** @return ids of everything that can be pinned on the board (collected evidence + suspects) */
    public List<String> getBoardItems() {
        List<String> items = new ArrayList<>(state.getCollectedEvidence());
        for (Suspect suspect : crimeCase.getSuspects()) {
            items.add(suspect.getId());
        }
        return items;
    }

    /**
     * Tries to connect two board items.
     *
     * @throws InvalidEvidenceException if an item is not on the board or both items are the same
     */
    public ConnectionResult connect(String itemA, String itemB) throws GameException {
        ensureOpen();
        if (itemA == null || itemB == null || itemA.equals(itemB)) {
            throw new InvalidEvidenceException("Select two different items to connect.", "Invalid pair " + itemA + "/" + itemB);
        }
        for (String item : new String[]{itemA, itemB}) {
            boolean isSuspect = crimeCase.findSuspect(item).isPresent();
            if (!isSuspect && !state.isCollected(item)) {
                throw new InvalidEvidenceException("You can only connect evidence that is in your inventory.",
                        "Board item not available: " + item);
            }
        }
        String key = ClueConnection.keyOf(itemA, itemB);
        if (state.hasConnection(key)) {
            return new ConnectionResult(ConnectionResult.Outcome.ALREADY_FOUND, itemA, itemB,
                    "You have already linked these two items.");
        }
        ClueConnection connection = crimeCase.findConnection(itemA, itemB).orElse(null);
        if (connection == null) {
            state.registerWrongConnection();
            return new ConnectionResult(ConnectionResult.Outcome.INCORRECT, itemA, itemB,
                    "No meaningful link between " + crimeCase.displayNameOf(itemA) + " and "
                            + crimeCase.displayNameOf(itemB) + ". (-" + ScoreCalculator.WRONG_CONNECTION_PENALTY + " points)");
        }
        state.addConnection(connection.getKey());
        state.touch();
        return new ConnectionResult(ConnectionResult.Outcome.CORRECT, itemA, itemB, connection.getDeduction());
    }

    /** @return the deductions discovered so far, in discovery order */
    public List<ClueConnection> getFoundConnections() {
        List<ClueConnection> found = new ArrayList<>();
        for (String key : state.getFoundConnections()) {
            String[] parts = key.split("\\|");
            crimeCase.findConnection(parts[0], parts[1]).ifPresent(found::add);
        }
        return found;
    }

    // ------------------------------------------------------------------ hints

    public int getHintsRemaining() {
        return Math.max(0, difficulty.getHintsPerCase() - state.getHintsUsed());
    }

    /**
     * Gives the most useful next step. Costs {@value ScoreCalculator#HINT_PENALTY} points.
     *
     * @throws GameException if no hints are left
     */
    public Hint useHint() throws GameException {
        ensureOpen();
        if (getHintsRemaining() == 0) {
            throw new GameException("You have used all of your hints for this case.");
        }
        state.registerHint();
        for (Evidence evidence : crimeCase.getEvidence()) {
            if (!state.isCollected(evidence.getId())) {
                return new Hint("Take a closer look at the " + evidence.getSceneObject()
                        + ". Something there does not belong.", evidence.getId());
            }
        }
        for (Suspect suspect : crimeCase.getSuspects()) {
            for (DialogueOption option : suspect.getDialogue()) {
                if (option.isConfrontation() && !state.isAsked(option.getId())) {
                    return new Hint("Confront " + suspect.getName() + " with the "
                            + crimeCase.displayNameOf(option.getRequiredEvidenceId()) + " in the interrogation room.", null);
                }
            }
        }
        for (ClueConnection connection : crimeCase.getConnections()) {
            if (!state.hasConnection(connection.getKey())) {
                return new Hint("On the evidence board, look for a link between "
                        + crimeCase.displayNameOf(connection.getEndpointA()) + " and "
                        + crimeCase.displayNameOf(connection.getEndpointB()) + ".", null);
            }
        }
        return new Hint("You have everything you need. Accuse the suspect whose story collapsed, "
                + "and present the evidence that ties them directly to the crime.", null);
    }

    // ------------------------------------------------------------------ verdict

    public int getAttemptsRemaining() {
        return Math.max(0, difficulty.getAccusationAttempts() - state.getAttemptsUsed());
    }

    /**
     * Validates and judges the final accusation.
     *
     * <p>A verdict is successful only if the accused is the culprit <b>and</b> at least two of
     * the presented evidence items directly prove the culprit's guilt. A correct guess without
     * proof counts as a failed attempt.</p>
     *
     * @param suspectId   the accused suspect
     * @param evidenceIds supporting evidence (at least two, all collected)
     * @throws InvalidSuspectException  if no valid suspect is selected
     * @throws InvalidEvidenceException if fewer than two collected evidence items are presented
     * @throws IOException              if the result cannot be saved
     */
    public VerdictResult submitVerdict(String suspectId, Collection<String> evidenceIds) throws GameException, IOException {
        Suspect accused = validateVerdict(suspectId, evidenceIds);
        Set<String> presented = new LinkedHashSet<>(evidenceIds);

        int validSupport = 0;
        for (String id : presented) {
            if (crimeCase.isProvingEvidence(id)) {
                validSupport++;
            }
        }
        boolean culpritCorrect = crimeCase.isCulprit(accused.getId());
        int evidenceTotal = crimeCase.getEvidence().size();

        if (culpritCorrect && validSupport >= 2) {
            closed = true;
            ScoreBreakdown score = calculator.calculate(crimeCase, state, true, validSupport);
            int accuracy = calculator.accuracy(crimeCase, state, validSupport, presented.size());
            Set<Achievement> earned = earnedAchievements();
            PlayerService.SolveRecord record = playerService.recordSolve(state.getPlayerName(), crimeCase,
                    score.getTotal(), earned);
            boolean perfect = state.getCollectedEvidence().size() == evidenceTotal
                    && state.getFoundConnections().size() == crimeCase.getConnections().size();
            return new VerdictResult(VerdictResult.Outcome.SOLVED, crimeCase.getId(), accused.getName(),
                    crimeCase.getExplanation(), getAttemptsRemaining(), 0, score, accuracy, calculator.grade(accuracy),
                    perfect ? crimeCase.getEndingPerfect() : crimeCase.getEndingStandard(), null,
                    record.getNewAchievements(), record.getUnlockedCaseId(), state.getElapsedSeconds(),
                    state.getCollectedEvidence().size(), evidenceTotal);
        }

        state.registerFailedAttempt();
        int remaining = getAttemptsRemaining();
        String feedback;
        VerdictResult.Outcome outcome;
        if (!culpritCorrect) {
            outcome = VerdictResult.Outcome.WRONG_SUSPECT;
            feedback = "Your accusation against " + accused.getName() + " collapsed. " + accused.getExonerationNote();
        } else {
            outcome = VerdictResult.Outcome.INSUFFICIENT_EVIDENCE;
            feedback = "The prosecutor rejected your case: the evidence you presented does not prove "
                    + accused.getName() + "'s guilt. Present at least two items that directly tie the accused to the crime.";
        }
        String revealed = null;
        String ending = null;
        if (remaining == 0) {
            closed = true;
            outcome = VerdictResult.Outcome.CASE_FAILED;
            revealed = crimeCase.findSuspect(crimeCase.getCulpritId()).map(Suspect::getName).orElse("Unknown");
            ending = crimeCase.getEndingFailed();
        }
        return new VerdictResult(outcome, crimeCase.getId(), accused.getName(), feedback, remaining,
                ScoreCalculator.WRONG_ACCUSATION_PENALTY, null, 0, "-", ending, revealed, List.of(), null,
                state.getElapsedSeconds(), state.getCollectedEvidence().size(), evidenceTotal);
    }

    /**
     * Checks the accusation input without judging it (used before the confirmation dialog).
     *
     * @return the accused suspect
     * @throws InvalidSuspectException  if no valid suspect is selected
     * @throws InvalidEvidenceException if fewer than two collected evidence items are presented
     * @throws GameException            if the case is closed or no attempts remain
     */
    public Suspect validateVerdict(String suspectId, Collection<String> evidenceIds) throws GameException {
        ensureOpen();
        Suspect accused = getSuspect(suspectId);
        Set<String> presented = new LinkedHashSet<>(evidenceIds == null ? List.of() : evidenceIds);
        if (presented.size() < 2) {
            throw new InvalidEvidenceException("Select at least two pieces of supporting evidence.",
                    "Only " + presented.size() + " evidence items presented");
        }
        for (String id : presented) {
            Evidence evidence = getEvidence(id);
            if (!state.isCollected(id)) {
                throw new InvalidEvidenceException("You can only present evidence from your inventory ("
                        + evidence.getName() + " is missing).", "Uncollected evidence presented: " + id);
            }
        }
        if (getAttemptsRemaining() == 0) {
            throw new GameException("You have no accusations left for this case.");
        }
        return accused;
    }

    private Set<Achievement> earnedAchievements() {
        Set<Achievement> earned = EnumSet.of(Achievement.FIRST_CASE);
        if (state.getCollectedEvidence().size() == crimeCase.getEvidence().size()) {
            earned.add(Achievement.SHARP_EYE);
        }
        if (state.getFoundConnections().size() == crimeCase.getConnections().size()) {
            earned.add(Achievement.MASTER_LOGICIAN);
        }
        if (state.getAttemptsUsed() == 0 && state.getHintsUsed() == 0) {
            earned.add(Achievement.FLAWLESS);
        }
        if (state.getElapsedSeconds() < crimeCase.getDifficulty().getParSeconds() / 2L) {
            earned.add(Achievement.SWIFT_JUSTICE);
        }
        return earned;
    }

    // ------------------------------------------------------------------ progress & time

    /** Adds elapsed time (called by the on-screen clock). */
    public void tick(long seconds) {
        if (!closed) {
            state.addElapsedSeconds(seconds);
        }
    }

    /** @return overall investigation progress 0-100 % (evidence 40 %, board 30 %, interviews 30 %) */
    public int getProgressPercent() {
        double evidence = (double) state.getCollectedEvidence().size() / crimeCase.getEvidence().size();
        double board = crimeCase.getConnections().isEmpty() ? 1
                : (double) state.getFoundConnections().size() / crimeCase.getConnections().size();
        double interviews = crimeCase.getDialogueCount() == 0 ? 1
                : (double) state.getAskedQuestions().size() / crimeCase.getDialogueCount();
        return (int) Math.round(evidence * 40 + board * 30 + interviews * 30);
    }

    /** @return points earned so far (without verdict and time bonus) */
    public int getRunningScore() {
        return calculator.runningScore(crimeCase, state);
    }

    public boolean isClosed() { return closed; }
    public CrimeCase getCrimeCase() { return crimeCase; }
    public InvestigationState getState() { return state; }
    public GameDifficulty getDifficulty() { return difficulty; }
}

// ======================================================================
// service/LeaderboardService.java
// ======================================================================
/**
 * LeaderboardService - builds the ranking from the player profiles and keeps leaderboard.txt
 * up to date.
 */
class LeaderboardService {

    private final LeaderboardRepository repository;

    public LeaderboardService(LeaderboardRepository repository) {
        this.repository = repository;
    }

    /**
     * Ranks players: highest score first, then most cases solved, then name.
     *
     * @return entries with their position set (1 = best)
     */
    public static List<LeaderboardEntry> rank(Collection<Detective> players) {
        List<LeaderboardEntry> entries = new ArrayList<>();
        for (Detective player : players) {
            entries.add(new LeaderboardEntry(player.getName(), player.getCasesSolved(), player.getTotalScore()));
        }
        Collections.sort(entries);
        for (int i = 0; i < entries.size(); i++) {
            entries.get(i).setPosition(i + 1);
        }
        return entries;
    }

    /** Re-ranks the players and rewrites leaderboard.txt. */
    public void refresh(Collection<Detective> players) throws IOException {
        repository.save(rank(players));
    }

    /** Reads the leaderboard back from leaderboard.txt (used by the Leaderboard screen). */
    public List<LeaderboardEntry> load() throws IOException {
        return repository.load();
    }
}

// ======================================================================
// service/PlayerService.java
// ======================================================================
/**
 * PlayerService - manages player profiles and their case progression.
 *
 * <p>Responsibilities:</p>
 * <ul>
 *     <li>create and look up profiles (players.txt);</li>
 *     <li>track locked / unlocked / solved cases and best scores (cases.txt);</li>
 *     <li>unlock the next case after a solve and award achievements;</li>
 *     <li>keep leaderboard.txt in sync.</li>
 * </ul>
 *
 * <p><b>Consistency rule:</b> cases.txt is the source of truth for scores. A player's total
 * score is always the <i>sum of their best score per case</i>, so replaying a solved case can
 * only improve the total by beating the previous best - it can never be farmed. The totals in
 * players.txt are recalculated from cases.txt when the game starts ("repair").</p>
 */
class PlayerService {

    private final PlayerRepository playerRepository;
    private final CaseStatusRepository caseStatusRepository;
    private final LeaderboardService leaderboardService;
    private final CaseRepository caseRepository;

    private final Map<String, Detective> players;
    private final Map<String, CaseProgress> statuses;

    /** Result of recording a solved case. */
    public static final class SolveRecord {
        private final boolean firstSolve;
        private final String unlockedCaseId;
        private final List<Achievement> newAchievements;

        SolveRecord(boolean firstSolve, String unlockedCaseId, List<Achievement> newAchievements) {
            this.firstSolve = firstSolve;
            this.unlockedCaseId = unlockedCaseId;
            this.newAchievements = List.copyOf(newAchievements);
        }

        public boolean isFirstSolve() { return firstSolve; }
        public String getUnlockedCaseId() { return unlockedCaseId; }
        public List<Achievement> getNewAchievements() { return newAchievements; }
    }

    /**
     * Loads all profiles and statuses. On the very first run (no players.txt) a few rival
     * detectives are created so the leaderboard is not empty.
     *
     * @throws IOException if a data file cannot be read or written
     */
    public PlayerService(PlayerRepository playerRepository, CaseStatusRepository caseStatusRepository,
                         LeaderboardService leaderboardService, CaseRepository caseRepository) throws IOException {
        this.playerRepository = playerRepository;
        this.caseStatusRepository = caseStatusRepository;
        this.leaderboardService = leaderboardService;
        this.caseRepository = caseRepository;
        boolean firstRun = !playerRepository.fileExists();
        this.players = playerRepository.loadAll();
        this.statuses = caseStatusRepository.loadAll();
        if (firstRun) {
            seedRivals();
        }
        for (Detective player : players.values()) {
            repair(player);
        }
        persist();
    }

    // ------------------------------------------------------------------ profiles

    /**
     * Creates a new player profile with Case 01 unlocked.
     *
     * @throws IllegalArgumentException if the name is invalid or already taken
     * @throws IOException              if the profile cannot be saved
     */
    public Detective createPlayer(String name) throws IOException {
        String valid = Detective.validateName(name);
        if (players.containsKey(valid.toLowerCase())) {
            throw new IllegalArgumentException("A detective called \"" + valid + "\" already exists.");
        }
        Detective detective = new Detective(valid);
        players.put(valid.toLowerCase(), detective);
        repair(detective);
        persist();
        return detective;
    }

    public Optional<Detective> findPlayer(String name) {
        if (name == null || name.isBlank()) {
            return Optional.empty();
        }
        return Optional.ofNullable(players.get(name.trim().toLowerCase()));
    }

    /** @return every profile, in file order */
    public List<Detective> getPlayers() {
        return new ArrayList<>(players.values());
    }

    // ------------------------------------------------------------------ case status

    /** @return the status row of a player's case (created on demand) */
    public CaseProgress getProgress(String player, String caseId) {
        CaseProgress progress = statuses.get(CaseStatusRepository.keyOf(player, caseId));
        if (progress == null) {
            Detective detective = findPlayer(player)
                    .orElseThrow(() -> new IllegalArgumentException("Unknown player " + player));
            repair(detective);
            progress = statuses.get(CaseStatusRepository.keyOf(player, caseId));
        }
        if (progress == null) {
            throw new IllegalArgumentException("Unknown case " + caseId);
        }
        return progress;
    }

    public CaseStatus getStatus(String player, String caseId) {
        return getProgress(player, caseId).getStatus();
    }

    /**
     * @throws CaseLockedException if the case is still locked for the player
     */
    public void ensurePlayable(String player, CrimeCase crimeCase) throws CaseLockedException {
        if (!getStatus(player, crimeCase.getId()).isPlayable()) {
            throw new CaseLockedException(crimeCase.getId(), crimeCase.getTitle());
        }
    }

    /**
     * Records a solved case: keeps the best score, unlocks the next case, awards achievements,
     * recalculates the totals and saves players.txt, cases.txt and leaderboard.txt.
     *
     * @param earned achievements earned by this particular solve
     * @throws IOException if the files cannot be written
     */
    public SolveRecord recordSolve(String player, CrimeCase crimeCase, int score, Set<Achievement> earned)
            throws IOException {
        Detective detective = findPlayer(player)
                .orElseThrow(() -> new IllegalArgumentException("Unknown player " + player));
        CaseProgress progress = getProgress(player, crimeCase.getId());
        boolean first = progress.recordSolve(score);

        String unlocked = null;
        Optional<CrimeCase> next = caseRepository.next(crimeCase.getId());
        if (next.isPresent()) {
            CaseProgress nextProgress = getProgress(player, next.get().getId());
            if (nextProgress.getStatus() == CaseStatus.LOCKED) {
                nextProgress.unlock();
                unlocked = next.get().getId();
            }
        }

        recalculateTotals(detective);
        List<Achievement> newOnes = new ArrayList<>();
        for (Achievement achievement : earned) {
            if (detective.addAchievement(achievement)) {
                newOnes.add(achievement);
            }
        }
        if (detective.getCasesSolved() == caseRepository.getAll().size()
                && detective.addAchievement(Achievement.CHIEF_INSPECTOR)) {
            newOnes.add(Achievement.CHIEF_INSPECTOR);
        }
        detective.touch();
        persist();
        return new SolveRecord(first, unlocked, newOnes);
    }

    /** Updates the "last played" date of a profile and saves it. */
    public void touch(String player) throws IOException {
        Optional<Detective> detective = findPlayer(player);
        if (detective.isPresent()) {
            detective.get().touch();
            persist();
        }
    }

    // ------------------------------------------------------------------ helpers

    /**
     * Makes the stored data consistent for a player: creates missing case rows, unlocks a case
     * if the previous one is solved and recalculates the totals.
     */
    private void repair(Detective detective) {
        List<CrimeCase> all = caseRepository.getAll();
        for (int i = 0; i < all.size(); i++) {
            CrimeCase crimeCase = all.get(i);
            String key = CaseStatusRepository.keyOf(detective.getName(), crimeCase.getId());
            CaseProgress row = statuses.get(key);
            if (row == null) {
                row = new CaseProgress(detective.getName(), crimeCase.getId(), crimeCase.getTitle(),
                        i == 0 ? CaseStatus.UNLOCKED : CaseStatus.LOCKED, 0, 0);
                statuses.put(key, row);
            }
            if (i == 0) {
                row.unlock();
            } else {
                CaseProgress previous = statuses.get(CaseStatusRepository.keyOf(detective.getName(), all.get(i - 1).getId()));
                if (previous != null && previous.getStatus() == CaseStatus.SOLVED) {
                    row.unlock();
                }
            }
        }
        recalculateTotals(detective);
    }

    private void recalculateTotals(Detective detective) {
        int total = 0;
        int solved = 0;
        for (CrimeCase crimeCase : caseRepository.getAll()) {
            CaseProgress row = statuses.get(CaseStatusRepository.keyOf(detective.getName(), crimeCase.getId()));
            if (row != null && row.getStatus() == CaseStatus.SOLVED) {
                total += row.getBestScore();
                solved++;
            }
        }
        detective.setTotalScore(total);
        detective.setCasesSolved(solved);
    }

    /** Writes players.txt, cases.txt and leaderboard.txt. */
    private void persist() throws IOException {
        playerRepository.saveAll(players.values());
        caseStatusRepository.saveAll(sortedStatuses());
        leaderboardService.refresh(players.values());
    }

    private Collection<CaseProgress> sortedStatuses() {
        Map<String, CaseProgress> ordered = new LinkedHashMap<>();
        for (Detective player : players.values()) {
            for (CrimeCase crimeCase : caseRepository.getAll()) {
                String key = CaseStatusRepository.keyOf(player.getName(), crimeCase.getId());
                CaseProgress row = statuses.get(key);
                if (row != null) {
                    ordered.put(key, row);
                }
            }
        }
        return ordered.values();
    }

    /**
     * Sample rival detectives created on the first run so the leaderboard has competition.
     * Their totals are consistent with their solved cases (sum of best scores).
     */
    private void seedRivals() {
        addRival("ShadowHunter", new int[]{3120, 3650, 0}, LocalDateTime.now().minusDays(12));
        addRival("CrimeSolver", new int[]{2870, 3010, 0}, LocalDateTime.now().minusDays(9));
        addRival("MysteryMind", new int[]{2540, 0, 0}, LocalDateTime.now().minusDays(5));
        addRival("NightOwl", new int[]{1460, 0, 0}, LocalDateTime.now().minusDays(2));
    }

    private void addRival(String name, int[] bestScores, LocalDateTime date) {
        Detective rival = new Detective(name, 0, 0, date, date);
        rival.addAchievement(Achievement.FIRST_CASE);
        players.put(name.toLowerCase(), rival);
        List<CrimeCase> all = caseRepository.getAll();
        for (int i = 0; i < all.size(); i++) {
            CrimeCase crimeCase = all.get(i);
            boolean solved = i < bestScores.length && bestScores[i] > 0;
            CaseStatus status = solved ? CaseStatus.SOLVED : (i == 0 ? CaseStatus.UNLOCKED : CaseStatus.LOCKED);
            statuses.put(CaseStatusRepository.keyOf(name, crimeCase.getId()),
                    new CaseProgress(name, crimeCase.getId(), crimeCase.getTitle(), status,
                            solved ? bestScores[i] : 0, solved ? 1 : 0));
        }
    }
}

// ======================================================================
// service/ScoreCalculator.java
// ======================================================================
/**
 * ScoreCalculator - the single place where points are calculated.
 *
 * <p><b>Scoring formula</b> (all constants below are public so tests can use them):</p>
 * <pre>
 *   + 100  per evidence item collected
 *   +  50  per evidence item analysed in the lab
 *   + 150  per correct clue connection on the evidence board
 *   +  40  per confrontation question asked (a question unlocked by evidence)
 *   +  10  per ordinary interrogation question asked
 *   +1000  for the correct verdict
 *   + 100  per valid supporting evidence item presented with the verdict
 *   +   0..500  time bonus = 500 x (par - elapsed) / par, never below 0
 *   -  50  per hint used
 *   -  25  per wrong connection on the board
 *   - 200  per wrong accusation
 *   subtotal is never below 0, then x difficulty multiplier (Easy 1.0, Medium 1.2, Hard 1.5)
 * </pre>
 *
 * <p><b>Investigation accuracy</b> (0-100 %):</p>
 * <pre>
 *   30 % evidence completeness  = collected / total evidence
 *   30 % deduction quality      = correct connections / (total connections + wrong connections)
 *   20 % verdict precision      = valid supporting evidence / evidence presented
 *   20 % first-time accuracy    = 1.0 first attempt, 0.5 second, 0.25 third
 * </pre>
 * <p>Grades: A+ from 95 %, A from 85 %, B from 70 %, C from 55 %, otherwise D.</p>
 */
class ScoreCalculator {

    public static final int EVIDENCE_POINTS = 100;
    public static final int ANALYSIS_POINTS = 50;
    public static final int CONNECTION_POINTS = 150;
    public static final int CONFRONTATION_POINTS = 40;
    public static final int QUESTION_POINTS = 10;
    public static final int VERDICT_POINTS = 1000;
    public static final int SUPPORT_POINTS = 100;
    public static final int MAX_TIME_BONUS = 500;
    public static final int HINT_PENALTY = 50;
    public static final int WRONG_CONNECTION_PENALTY = 25;
    public static final int WRONG_ACCUSATION_PENALTY = 200;

    /**
     * Calculates the full score of a case.
     *
     * @param crimeCase      the case being played
     * @param state          what the player has done
     * @param verdictCorrect {@code true} when the final verdict succeeded
     * @param validSupport   number of valid supporting evidence items presented with the verdict
     * @return the itemised score
     */
    public ScoreBreakdown calculate(CrimeCase crimeCase, InvestigationState state,
                                    boolean verdictCorrect, int validSupport) {
        int evidence = state.getCollectedEvidence().size() * EVIDENCE_POINTS;
        int analysis = state.getAnalyzedEvidence().size() * ANALYSIS_POINTS;
        int connections = state.getFoundConnections().size() * CONNECTION_POINTS;
        int interrogation = interrogationPoints(crimeCase, state);
        int verdict = verdictCorrect ? VERDICT_POINTS : 0;
        int support = verdictCorrect ? Math.max(0, validSupport) * SUPPORT_POINTS : 0;
        int time = verdictCorrect ? timeBonus(state.getElapsedSeconds(), crimeCase.getDifficulty().getParSeconds()) : 0;
        return new ScoreBreakdown(evidence, analysis, connections, interrogation, verdict, support, time,
                state.getHintsUsed() * HINT_PENALTY,
                state.getWrongConnections() * WRONG_CONNECTION_PENALTY,
                state.getAttemptsUsed() * WRONG_ACCUSATION_PENALTY,
                crimeCase.getDifficulty().getScoreMultiplier());
    }

    /** Points earned from interrogation questions already asked. */
    public int interrogationPoints(CrimeCase crimeCase, InvestigationState state) {
        int points = 0;
        for (String questionId : state.getAskedQuestions()) {
            DialogueOption option = crimeCase.findDialogue(questionId).orElse(null);
            if (option != null) {
                points += option.isConfrontation() ? CONFRONTATION_POINTS : QUESTION_POINTS;
            }
        }
        return points;
    }

    /**
     * Linear time bonus: full bonus at 0 seconds, nothing at or after the par time.
     *
     * @throws IllegalArgumentException if the par time is not positive
     */
    public int timeBonus(long elapsedSeconds, int parSeconds) {
        if (parSeconds <= 0) {
            throw new IllegalArgumentException("Par time must be positive");
        }
        if (elapsedSeconds >= parSeconds) {
            return 0;
        }
        long remaining = parSeconds - Math.max(0, elapsedSeconds);
        return (int) Math.round(MAX_TIME_BONUS * (double) remaining / parSeconds);
    }

    /**
     * Calculates the investigation accuracy percentage (see class comment).
     *
     * @param presented number of evidence items presented with the successful verdict
     */
    public int accuracy(CrimeCase crimeCase, InvestigationState state, int validSupport, int presented) {
        double evidenceRatio = (double) state.getCollectedEvidence().size() / crimeCase.getEvidence().size();
        int connectionTotal = crimeCase.getConnections().size() + state.getWrongConnections();
        double deductionRatio = connectionTotal == 0 ? 0 : (double) state.getFoundConnections().size() / connectionTotal;
        double verdictRatio = presented == 0 ? 0 : (double) validSupport / presented;
        double attemptFactor = 1.0 / Math.pow(2, Math.min(state.getAttemptsUsed(), 2));
        double score = evidenceRatio * 30 + deductionRatio * 30 + verdictRatio * 20 + attemptFactor * 20;
        return (int) Math.round(Math.min(100, Math.max(0, score)));
    }

    /** Converts an accuracy percentage into a letter grade. */
    public String grade(int accuracy) {
        if (accuracy >= 95) {
            return "A+";
        }
        if (accuracy >= 85) {
            return "A";
        }
        if (accuracy >= 70) {
            return "B";
        }
        if (accuracy >= 55) {
            return "C";
        }
        return "D";
    }

    /**
     * Points earned so far, shown live in the investigation header (no verdict, no time bonus).
     */
    public int runningScore(CrimeCase crimeCase, InvestigationState state) {
        return calculate(crimeCase, state, false, 0).getTotal();
    }
}

// ======================================================================
// ui/Backdrop.java
// ======================================================================
/**
 * Backdrop - a full-screen background picture (scaled to cover) with a dark shade on top so
 * the text stays readable. Every non-investigation screen extends or uses it.
 */
class Backdrop extends JPanel {

    /** The kind of ambient animation drawn over the picture. */
    public enum Mood { DUST, RAIN, CONFETTI, EMBERS }

    private static final double PAD = 0.07;          // extra picture size used for the slow camera drift
    private final BufferedImage original;
    private final boolean shadeLeft;
    private final int darkness;
    private final Mood mood;
    private final Timer ticker;
    private BufferedImage picture;
    private BufferedImage shade;
    private int builtWidth = -1;
    private int builtHeight = -1;
    private final BufferedImage sprite = Fx.softDot(Palette.gold);
    private final BufferedImage emberSprite = Fx.softDot(new Color(0xFF7A4A));
    private final double[][] motes = Fx.seeds(46, 11);     // x, y, speed, phase, size
    private final double[][] drops = Fx.seeds(120, 23);
    private final double[][] bits = Fx.seeds(110, 37);

    /**
     * @param path      classpath image
     * @param shadeLeft darken the left side more (used by the main menu where the buttons are)
     * @param darkness  0-255 strength of the overall dark overlay
     */
    public Backdrop(String path, LayoutManager layout, boolean shadeLeft, int darkness) {
        super(layout);
        this.original = ResourceLoader.image(path);
        this.shadeLeft = shadeLeft;
        this.darkness = darkness;
        String p = path == null ? "" : path;
        this.mood = p.contains("menu") || p.contains("splash") ? Mood.RAIN
                : p.contains("success") ? Mood.CONFETTI
                : p.contains("failure") ? Mood.EMBERS : Mood.DUST;
        setOpaque(true);
        setBackground(Palette.BLACK);
        ticker = new Timer(33, e -> {
            if (isShowing()) {
                repaint();
            }
        });
    }

    @Override
    public void addNotify() {
        super.addNotify();
        ticker.start();
    }

    @Override
    public void removeNotify() {
        ticker.stop();
        super.removeNotify();
    }

    private void rebuild(int w, int h) {
        int pw = (int) Math.ceil(w * (1 + PAD));
        int ph = (int) Math.ceil(h * (1 + PAD));
        picture = Ui.cover(original, pw, ph);
        shade = new BufferedImage(w, h, BufferedImage.TYPE_INT_ARGB);
        Graphics2D s = shade.createGraphics();
        s.setColor(new Color(5, 8, 12, darkness));
        s.fillRect(0, 0, w, h);
        if (shadeLeft) {
            s.setPaint(new GradientPaint(0, 0, new Color(5, 8, 12, 235), w * 0.62f, 0, new Color(5, 8, 12, 0)));
            s.fillRect(0, 0, w, h);
        }
        float radius = (float) Math.hypot(w, h) / 2f;
        s.setPaint(new RadialGradientPaint(new Point2D.Float(w / 2f, h / 2f), radius, new float[]{0.45f, 1f},
                new Color[]{new Color(0, 0, 0, 0), new Color(0, 0, 0, 130)}));
        s.fillRect(0, 0, w, h);
        s.dispose();
        builtWidth = w;
        builtHeight = h;
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        int w = getWidth();
        int h = getHeight();
        if (w <= 0 || h <= 0) {
            return;
        }
        if (picture == null || builtWidth != w || builtHeight != h) {
            rebuild(w, h);
        }
        double t = Fx.seconds();
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        // slow "camera drift" over the picture
        double padX = picture.getWidth() - w;
        double padY = picture.getHeight() - h;
        double ox = -padX * (0.5 + 0.5 * Math.sin(t * 0.13));
        double oy = -padY * (0.5 + 0.5 * Math.cos(t * 0.09));
        g.drawImage(picture, java.awt.geom.AffineTransform.getTranslateInstance(ox, oy), null);
        g.drawImage(shade, 0, 0, null);

        switch (mood) {
            case RAIN:
                paintRain(g, w, h, t);
                paintDust(g, w, h, t, sprite, 0.7, 1.0);
                paintLightning(g, w, h, t);
                break;
            case CONFETTI:
                paintDust(g, w, h, t, sprite, 0.9, 1.0);
                paintConfetti(g, w, h, t);
                break;
            case EMBERS:
                paintDust(g, w, h, t, emberSprite, 2.4, 1.15);
                double pulse = 0.5 + 0.5 * Math.sin(t * 1.6);
                g.setPaint(new RadialGradientPaint(new Point2D.Float(w / 2f, h / 2f), (float) Math.hypot(w, h) / 2f,
                        new float[]{0.55f, 1f}, new Color[]{new Color(120, 10, 20, 0),
                        new Color(120, 10, 20, (int) (40 + 55 * pulse))}));
                g.fillRect(0, 0, w, h);
                break;
            default:
                paintDust(g, w, h, t, sprite, 1.0, 1.0);
                break;
        }
        g.dispose();
    }

    private void paintDust(Graphics2D g, int w, int h, double t, BufferedImage dot, double speed, double sizeScale) {
        for (double[] m : motes) {
            double rise = (m[1] - t * (0.006 + 0.012 * m[2]) * speed) % 1.0;
            if (rise < 0) {
                rise += 1.0;
            }
            double x = (m[0] + 0.015 * Math.sin(t * (0.3 + m[2]) + m[3] * 6.28)) * w;
            double y = rise * h;
            double twinkle = 0.5 + 0.5 * Math.sin(t * (0.8 + m[2] * 1.6) + m[3] * 6.28);
            double size = (5 + 15 * m[4]) * sizeScale;
            float alpha = (float) (0.12 + 0.55 * twinkle * (0.4 + 0.6 * m[2]));
            g.setComposite(java.awt.AlphaComposite.SrcOver.derive(Math.min(1f, alpha)));
            g.drawImage(dot, (int) (x - size / 2), (int) (y - size / 2), (int) size, (int) size, null);
        }
        g.setComposite(java.awt.AlphaComposite.SrcOver);
    }

    private void paintRain(Graphics2D g, int w, int h, double t) {
        g.setStroke(new BasicStroke(1.1f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        for (double[] d : drops) {
            double speed = 0.55 + 0.9 * d[2];
            double fy = (d[1] + t * speed) % 1.0;
            double fx = (d[0] - t * 0.05 * speed + 1.0) % 1.0;
            double len = 12 + 22 * d[4];
            double x = fx * (w + 60);
            double y = fy * (h + 40) - 20;
            int alpha = (int) (28 + 50 * d[3]);
            g.setColor(new Color(176, 200, 232, alpha));
            g.draw(new java.awt.geom.Line2D.Double(x, y, x - len * 0.22, y - len));
        }
    }

    private void paintLightning(Graphics2D g, int w, int h, double t) {
        double phase = (t + 4.0) % 13.0;
        double flash = 0;
        if (phase > 12.0 && phase < 12.12) {
            flash = 0.85;
        } else if (phase > 12.2 && phase < 12.38) {
            flash = 0.55 * (1 - (phase - 12.2) / 0.18);
        } else if (phase >= 12.38 && phase < 12.9) {
            flash = 0.12 * (1 - (phase - 12.38) / 0.52);
        }
        if (flash > 0.01) {
            g.setColor(new Color(170, 190, 255, (int) (62 * flash)));
            g.fillRect(0, 0, w, h);
            g.setPaint(new GradientPaint(w * 0.6f, 0, new Color(220, 230, 255, (int) (90 * flash)),
                    w * 0.6f, h * 0.7f, new Color(220, 230, 255, 0)));
            g.fillRect((int) (w * 0.58), 0, (int) (w * 0.42), h);
        }
    }

    private void paintConfetti(Graphics2D g, int w, int h, double t) {
        Color[] palette = {Palette.gold, Palette.goldWarm, Palette.TEXT, Palette.GREEN, new Color(0xF2C2C6)};
        for (int i = 0; i < bits.length; i++) {
            double[] b = bits[i];
            double speed = 0.07 + 0.09 * b[2];
            double fy = (b[1] + t * speed) % 1.0;
            double x = (b[0] + 0.04 * Math.sin(t * (0.6 + b[3]) + b[4] * 6.28)) * w;
            double y = fy * (h + 40) - 20;
            double spin = t * (1.5 + 3 * b[2]) + b[3] * 6.28;
            double fade = Math.min(1.0, Math.min(fy * 8, (1 - fy) * 3));
            Color c = palette[i % palette.length];
            g.setColor(Palette.alpha(c, (int) (200 * fade)));
            java.awt.geom.AffineTransform old = g.getTransform();
            g.translate(x, y);
            g.rotate(spin);
            g.scale(1.0, Math.abs(Math.cos(spin * 1.3)) * 0.9 + 0.1);
            double size = 5 + 6 * b[4];
            g.fill(new Rectangle2DFloat(-size / 2, -size, size, size * 2));
            g.setTransform(old);
        }
    }

    /** Tiny helper so the confetti pieces are plain rectangles. */
    private static final class Rectangle2DFloat extends java.awt.geom.Rectangle2D.Double {
        Rectangle2DFloat(double x, double y, double w, double h) {
            super(x, y, w, h);
        }
    }
}

// ======================================================================
// ui/Fx.java
// ======================================================================
/**
 * Fx - small helpers for the animations: a shared clock, easing curves, colour blending,
 * pseudo-random but repeatable particle seeds and a soft glowing dot sprite.
 */
final class Fx {

    private static final long START = System.nanoTime();

    private Fx() {
    }

    /** @return seconds since the game started */
    static double seconds() {
        return (System.nanoTime() - START) / 1e9;
    }

    /** @return milliseconds on a monotonic clock */
    static long millis() {
        return System.nanoTime() / 1_000_000L;
    }

    /** Fast start, soft landing: 0..1 to 0..1. */
    static double easeOut(double t) {
        t = Math.max(0, Math.min(1, t));
        double u = 1 - t;
        return 1 - u * u * u;
    }

    /** Slight overshoot, used for pop-ins. */
    static double easeBack(double t) {
        t = Math.max(0, Math.min(1, t));
        double c1 = 1.4;
        double c3 = c1 + 1;
        double u = t - 1;
        return 1 + c3 * u * u * u + c1 * u * u;
    }

    static Color lerp(Color a, Color b, double t) {
        t = Math.max(0, Math.min(1, t));
        return new Color(
                (int) Math.round(a.getRed() + (b.getRed() - a.getRed()) * t),
                (int) Math.round(a.getGreen() + (b.getGreen() - a.getGreen()) * t),
                (int) Math.round(a.getBlue() + (b.getBlue() - a.getBlue()) * t),
                (int) Math.round(a.getAlpha() + (b.getAlpha() - a.getAlpha()) * t));
    }

    /** @return {@code count} rows of 5 repeatable numbers between 0 and 1 */
    static double[][] seeds(int count, long seed) {
        java.util.Random random = new java.util.Random(seed);
        double[][] result = new double[count][5];
        for (double[] row : result) {
            for (int i = 0; i < row.length; i++) {
                row[i] = random.nextDouble();
            }
        }
        return result;
    }

    /** A soft round glow in the given colour (transparent edges), used for dust and sparks. */
    static BufferedImage softDot(Color colour) {
        int s = 32;
        BufferedImage image = new BufferedImage(s, s, BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = image.createGraphics();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setPaint(new RadialGradientPaint(new Point2D.Float(s / 2f, s / 2f), s / 2f, new float[]{0f, 0.35f, 1f},
                new Color[]{new Color(255, 250, 235, 255),
                        new Color(colour.getRed(), colour.getGreen(), colour.getBlue(), 190),
                        new Color(colour.getRed(), colour.getGreen(), colour.getBlue(), 0)}));
        g.fillRect(0, 0, s, s);
        g.dispose();
        return image;
    }
}

// ======================================================================
// ui/Card.java
// ======================================================================
/**
 * Card - a translucent dark panel with a thin gold outline, used for every "box" on screen.
 */
class Card extends JPanel {

    private Color fill = Palette.alpha(Palette.BLACK, 214);
    private Color outline = Palette.alpha(Palette.gold, 140);
    private int radius = 10;
    private int entranceDelay = -1;
    private long entranceStart;
    private Timer entranceTimer;

    public Card(LayoutManager layout) {
        super(layout);
        setOpaque(false);
        setBorder(BorderFactory.createEmptyBorder(16, 18, 16, 18));
    }

    /** The card fades in and slides up shortly after it appears (delay in milliseconds). */
    public Card withEntrance(int delayMillis) {
        this.entranceDelay = delayMillis;
        return this;
    }

    @Override
    public void addNotify() {
        super.addNotify();
        if (entranceDelay >= 0) {
            entranceStart = Fx.millis() + entranceDelay;
            entranceTimer = new Timer(16, e -> {
                repaint();
                if (Fx.millis() - entranceStart > 600 && entranceTimer != null) {
                    entranceTimer.stop();
                    entranceDelay = -1;
                }
            });
            entranceTimer.start();
        }
    }

    @Override
    public void removeNotify() {
        if (entranceTimer != null) {
            entranceTimer.stop();
        }
        super.removeNotify();
    }

    @Override
    public void paint(Graphics g0) {
        if (entranceDelay < 0) {
            super.paint(g0);
            return;
        }
        double p = Fx.easeOut((Fx.millis() - entranceStart) / 520.0);
        if (p >= 1) {
            super.paint(g0);
            return;
        }
        Graphics2D g = (Graphics2D) g0.create();
        g.translate(0, 26 * (1 - p));
        g.setComposite(java.awt.AlphaComposite.SrcOver.derive((float) Math.max(0, p)));
        super.paint(g);
        g.dispose();
    }

    public Card withFill(Color color) {
        this.fill = color;
        return this;
    }

    public Card withOutline(Color color) {
        this.outline = color;
        return this;
    }

    public Card withPadding(int top, int left, int bottom, int right) {
        setBorder(BorderFactory.createEmptyBorder(top, left, bottom, right));
        return this;
    }

    public Card withRadius(int radius) {
        this.radius = radius;
        return this;
    }

    @Override
    protected void paintComponent(Graphics g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        RoundRectangle2D shape = new RoundRectangle2D.Float(0.5f, 0.5f, getWidth() - 1f, getHeight() - 1f, radius, radius);
        g.setColor(fill);
        g.fill(shape);
        if (outline != null) {
            g.setColor(outline);
            g.setStroke(new BasicStroke(1.2f));
            g.draw(shape);
        }
        g.dispose();
        super.paintComponent(g0);
    }
}

// ======================================================================
// ui/CaseFailedScreen.java
// ======================================================================
/**
 * CaseFailedScreen - shown after a wrong accusation (retry possible) or when all accusation
 * attempts are used up (the culprit is revealed and the case ends).
 */
class CaseFailedScreen extends Backdrop implements ScreenController {

    private final GameContext context = GameContext.get();
    private final VerdictResult result = context.getLastVerdict();

    public CaseFailedScreen() {
        super("/images/backgrounds/failure.jpg", new GridBagLayout(), false, 120);
        if (result == null || result.isSolved()) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        CrimeCase crimeCase = context.getCaseRepository().find(result.getCaseId()).orElse(null);
        boolean failed = result.getOutcome() == VerdictResult.Outcome.CASE_FAILED;
        Color red = new Color(0xD85A66);

        JLabel banner = Ui.label(failed ? "CASE FAILED" : "WRONG ACCUSATION", Palette.serif(Font.BOLD, 40), red);
        banner.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(red, 2, true), BorderFactory.createEmptyBorder(6, 34, 6, 34)));
        JPanel bannerRow = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
        bannerRow.add(banner);
        JLabel caseTitle = Ui.label(crimeCase == null ? "" : crimeCase.getNumberLabel() + "  -  "
                + crimeCase.getTitle().toUpperCase(), Palette.serif(Font.BOLD, 18), Palette.TEXT);
        JPanel titleRow = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
        titleRow.add(caseTitle);

        JPanel facts = Ui.transparent(new GridBagLayout());
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(4, 20, 4, 20);
        c.gridy = 0;
        c.gridx = 0;
        facts.add(Ui.kicker("Penalty"), c);
        c.gridx = 1;
        facts.add(Ui.kicker("Attempts remaining"), c);
        c.gridy = 1;
        c.gridx = 0;
        facts.add(Ui.label("-" + result.getPenalty(), Palette.serif(Font.BOLD, 34), red), c);
        c.gridx = 1;
        facts.add(Ui.label(String.valueOf(result.getAttemptsRemaining()), Palette.serif(Font.BOLD, 34), Palette.TEXT), c);

        JPanel column = Ui.transparent(new java.awt.GridLayout(0, 1, 0, 10));
        column.add(wrapCentre(Ui.wrappedCentered(result.getFeedback(), 560, Palette.sans(Font.PLAIN, 15), Palette.TEXT)));
        column.add(wrapCentre(facts));
        if (failed) {
            column.add(wrapCentre(Ui.label("The culprit was  " + result.getRevealedCulprit(),
                    Palette.serif(Font.BOLD, 22), Palette.gold)));
            column.add(wrapCentre(Ui.wrappedCentered(result.getEnding(), 560, Palette.sans(Font.PLAIN, 14), Palette.MUTED)));
        }
        column.add(wrapCentre(Ui.wrappedCentered(failed ? "Re-open the case file and try again?"
                : "The penalty is deducted from this case's final score. Do you want to try again?",
                560, Palette.sans(Font.BOLD, 14), Palette.gold)));

        GameButton retry = new GameButton(failed ? "START CASE AGAIN" : "RETRY INVESTIGATION", GameButton.Style.PRIMARY);
        retry.addActionListener(e -> onRetry(failed));
        GameButton menu = new GameButton("Main Menu");
        menu.addActionListener(e -> onMenu());
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 12, 0));
        buttons.add(retry);
        buttons.add(menu);

        Card card = new Card(new BorderLayout(0, 14)).withPadding(26, 34, 24, 34).withOutline(Palette.alpha(red, 190));
        JPanel top = Ui.column(10, bannerRow, titleRow);
        card.add(top, BorderLayout.NORTH);
        card.add(column, BorderLayout.CENTER);
        card.add(buttons, BorderLayout.SOUTH);
        add(card);
    }

    private static JPanel wrapCentre(javax.swing.JComponent component) {
        JPanel row = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
        row.add(component);
        return row;
    }

    private void onRetry(boolean failed) {
        if (failed) {
            context.endSession();
            CaseLauncher.start(result.getCaseId());
        } else if (context.getSession().isPresent()) {
            Navigator.goTo(Screen.CRIME_SCENE);
        } else {
            Navigator.goTo(Screen.CONTINUE_GAME);
        }
    }

    private void onMenu() {
        try {
            context.saveCurrentGame();
        } catch (IOException e) {
            Dialogs.unexpected("Your progress could not be saved", e);
        }
        context.endSession();
        Navigator.goTo(Screen.MAIN_MENU);
    }

    @Override
    public void onShow() {
        if (result != null) {
            AudioManager.get().play(AudioManager.Sfx.FAIL);
        }
    }

    @Override
    public void onHide() {
        // nothing to release
    }
}

// ======================================================================
// ui/CaseFilesScreen.java
// ======================================================================
/**
 * CaseFilesScreen - the dossier of every case: briefing, persons of interest and, once the
 * case is solved, the full solution and timeline. Unsolved solutions stay "classified".
 */
class CaseFilesScreen extends Backdrop {

    private static final int TEXT_WIDTH = 640;

    private final GameContext context = GameContext.get();
    private final JPanel caseList = Ui.transparent(null);
    private final JPanel detailBox = Ui.transparent(null);
    private final JScrollPane detailScroll;

    public CaseFilesScreen() {
        super("/images/backgrounds/office_blur.jpg", new BorderLayout(), false, 120);
        add(new TopBar("<  Back", e -> {
            context.setFocusedCaseId(null);
            Navigator.goTo(Screen.MAIN_MENU);
        }, "CASE FILES"), BorderLayout.NORTH);

        caseList.setLayout(new BoxLayout(caseList, BoxLayout.Y_AXIS));
        detailBox.setLayout(new BoxLayout(detailBox, BoxLayout.Y_AXIS));

        Card left = new Card(new BorderLayout(0, 10)).withPadding(14, 14, 14, 14);
        left.add(Ui.sectionHeader("Cases"), BorderLayout.NORTH);
        javax.swing.JScrollPane listScroll = new javax.swing.JScrollPane(caseList,
                ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED, ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        listScroll.setOpaque(false);
        listScroll.getViewport().setOpaque(false);
        listScroll.setBorder(null);
        listScroll.getVerticalScrollBar().setUnitIncrement(18);
        left.add(listScroll, BorderLayout.CENTER);
        left.setPreferredSize(new Dimension(290, 100));

        JPanel detailHolder = Ui.transparent(new BorderLayout());
        detailHolder.setBorder(BorderFactory.createEmptyBorder(4, 8, 4, 8));
        detailHolder.add(detailBox, BorderLayout.NORTH);
        detailScroll = new JScrollPane(detailHolder, ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        detailScroll.setOpaque(false);
        detailScroll.getViewport().setOpaque(false);
        detailScroll.setBorder(null);
        detailScroll.getVerticalScrollBar().setUnitIncrement(18);
        Card right = new Card(new BorderLayout()).withPadding(14, 14, 14, 6);
        right.add(detailScroll, BorderLayout.CENTER);

        JPanel body = Ui.transparent(new BorderLayout(16, 0));
        body.setBorder(BorderFactory.createEmptyBorder(16, 18, 18, 18));
        body.add(left, BorderLayout.WEST);
        body.add(right, BorderLayout.CENTER);
        add(body, BorderLayout.CENTER);

        String focus = context.getFocusedCaseId();
        CrimeCase first = context.getCaseRepository().getAll().get(0);
        CrimeCase selected = focus == null ? first : context.getCaseRepository().find(focus).orElse(first);
        buildList(selected);
        showCase(selected);
    }

    private CaseStatus statusOf(CrimeCase crimeCase) {
        return context.getCurrentPlayer()
                .map(p -> context.getPlayerService().getStatus(p.getName(), crimeCase.getId()))
                .orElse(crimeCase.getNumber() == 1 ? CaseStatus.UNLOCKED : CaseStatus.LOCKED);
    }

    private void buildList(CrimeCase selected) {
        caseList.removeAll();
        for (CrimeCase crimeCase : context.getCaseRepository().getAll()) {
            CaseStatus status = statusOf(crimeCase);
            Card item = new Card(null).withPadding(8, 8, 8, 8).withFill(Palette.alpha(Palette.NAVY, 220))
                    .withOutline(crimeCase == selected ? Palette.gold : Palette.alpha(Palette.goldWarm, 70));
            item.setLayout(new BoxLayout(item, BoxLayout.Y_AXIS));
            ImageFrame cover = new ImageFrame(crimeCase.getCoverImage(), 238, 100, 4, true, status == CaseStatus.LOCKED);
            JPanel badges = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 6, 0));
            badges.add(Ui.difficultyBadge(crimeCase.getDifficulty()));
            badges.add(Ui.statusBadge(status));
            for (JComponent c : new JComponent[]{cover, Ui.kicker(crimeCase.getNumberLabel()),
                    Ui.label(crimeCase.getTitle(), Palette.serif(Font.BOLD, 16), Palette.gold), badges}) {
                c.setAlignmentX(Component.LEFT_ALIGNMENT);
                item.add(c);
                item.add(Box.createVerticalStrut(4));
            }
            item.setMaximumSize(new Dimension(Integer.MAX_VALUE, 210));
            item.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
            item.addMouseListener(new MouseAdapter() {
                @Override
                public void mouseClicked(MouseEvent e) {
                    buildList(crimeCase);
                    showCase(crimeCase);
                }
            });
            caseList.add(item);
            caseList.add(Box.createVerticalStrut(10));
        }
        caseList.revalidate();
        caseList.repaint();
    }

    private void showCase(CrimeCase crimeCase) {
        detailBox.removeAll();
        CaseStatus status = statusOf(crimeCase);
        Detective player = context.getCurrentPlayer().orElse(null);

        ImageFrame cover = new ImageFrame(crimeCase.getCoverImage(), TEXT_WIDTH, 200, 5, true, false);
        if (status == CaseStatus.SOLVED) {
            cover.withStamp("CASE CLOSED", Palette.GREEN, -8, 30);
        } else if (status == CaseStatus.LOCKED) {
            cover.withStamp("CLASSIFIED", new Color(0xD85A66), -8, 30);
        }
        addDetail(cover, 10);
        addDetail(Ui.kicker(crimeCase.getNumberLabel() + "  |  " + crimeCase.getDifficulty().getLabel()
                + "  |  " + status.getLabel()), 4);
        addDetail(Ui.label(crimeCase.getTitle().toUpperCase(), Palette.serif(Font.BOLD, 30), Palette.gold), 4);
        addDetail(Ui.wrapped(crimeCase.getLocation() + "   |   Victim: " + crimeCase.getVictim(), TEXT_WIDTH,
                Palette.sans(Font.PLAIN, 13), Palette.MUTED), 4);
        if (player != null) {
            CaseProgress progress = context.getPlayerService().getProgress(player.getName(), crimeCase.getId());
            addDetail(Ui.label("Best score: " + progress.getBestScore() + "   |   Times solved: "
                    + progress.getTimesSolved(), Palette.sans(Font.BOLD, 14), Palette.gold), 8);
        }

        addDetail(Ui.sectionHeader("Briefing"), 4);
        addDetail(Ui.body(crimeCase.getBriefing(), TEXT_WIDTH), 12);

        addDetail(Ui.sectionHeader("Persons of interest"), 6);
        JPanel suspects = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 16, 0));
        for (Suspect suspect : crimeCase.getSuspects()) {
            JPanel box = Ui.transparent(null);
            box.setLayout(new BoxLayout(box, BoxLayout.Y_AXIS));
            box.add(wrapLeft(new ImageFrame(suspect.getPortraitPath(), 150, 170, 4, true, false)));
            box.add(Box.createVerticalStrut(6));
            box.add(wrapLeft(Ui.label(suspect.getName(), Palette.serif(Font.BOLD, 15), Palette.gold)));
            box.add(wrapLeft(Ui.muted(suspect.getOccupation())));
            if (status == CaseStatus.SOLVED && crimeCase.isCulprit(suspect.getId())) {
                box.add(Box.createVerticalStrut(4));
                box.add(wrapLeft(Ui.badge("CULPRIT", new Color(210, 90, 90, 72), new Color(0xF08A8A))));
            }
            suspects.add(box);
        }
        addDetail(suspects, 12);

        addDetail(Ui.sectionHeader("Solution"), 6);
        if (status == CaseStatus.SOLVED) {
            String culprit = crimeCase.findSuspect(crimeCase.getCulpritId()).map(Suspect::getName).orElse("?");
            addDetail(Ui.label("Culprit: " + culprit, Palette.serif(Font.BOLD, 20), Palette.TEXT), 4);
            addDetail(Ui.body("Motive: " + crimeCase.getMotive(), TEXT_WIDTH), 6);
            addDetail(Ui.body(crimeCase.getExplanation(), TEXT_WIDTH), 12);
            addDetail(Ui.sectionHeader("Timeline of events"), 6);
            for (String entry : crimeCase.getTimeline()) {
                addDetail(Ui.body("▸  " + entry, TEXT_WIDTH), 4);
            }
        } else {
            addDetail(Ui.muted("Classified until you solve this case."), 8);
        }

        GameButton open = new GameButton(status == CaseStatus.LOCKED ? "LOCKED - SOLVE THE PREVIOUS CASE"
                : status == CaseStatus.SOLVED ? "REPLAY INVESTIGATION" : "OPEN INVESTIGATION", GameButton.Style.PRIMARY);
        open.setEnabled(status != CaseStatus.LOCKED);
        open.addActionListener(e -> CaseLauncher.start(crimeCase.getId()));
        detailBox.add(Box.createVerticalStrut(14));
        addDetail(open, 10);
        detailBox.revalidate();
        detailBox.repaint();
        SwingUtilities.invokeLater(() -> detailScroll.getVerticalScrollBar().setValue(0));
    }

    private void addDetail(JComponent component, int gapAfter) {
        if (component == null) {
            return;
        }
        component.setAlignmentX(Component.LEFT_ALIGNMENT);
        detailBox.add(component);
        detailBox.add(Box.createVerticalStrut(gapAfter));
    }

    private static JComponent wrapLeft(JComponent component) {
        JPanel holder = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 0, 0));
        holder.add(component);
        holder.setAlignmentX(Component.LEFT_ALIGNMENT);
        return holder;
    }
}

// ======================================================================
// ui/CaseLauncher.java
// ======================================================================
/**
 * CaseLauncher - the single place that starts a case, so every "Play" button behaves the same:
 * make sure a profile exists, warn before a saved investigation is replaced, then open the
 * crime scene. Failures (locked case, unreadable save) become friendly dialogs.
 */
final class CaseLauncher {

    private CaseLauncher() {
    }

    /** @return {@code true} if the case was started */
    public static boolean start(String caseId) {
        GameContext context = GameContext.get();
        if (context.getCurrentPlayer().isEmpty() && ProfileDialog.show().isEmpty()) {
            return false;
        }
        try {
            if (context.hasSavedGame()) {
                Optional<InvestigationState> saved = Optional.empty();
                try {
                    saved = context.peekSavedGame();
                } catch (GameException corrupted) {
                    Dialogs.gameError(corrupted);
                }
                if (saved.isPresent()) {
                    String savedTitle = context.getCaseRepository().find(saved.get().getCaseId())
                            .map(CrimeCase::toString).orElse(saved.get().getCaseId());
                    boolean replace = Dialogs.confirm("Replace saved investigation?",
                            "You have a saved investigation of " + savedTitle
                                    + ".\nStarting this case will replace it.", "Start New Case");
                    if (!replace) {
                        return false;
                    }
                }
            }
            context.startNewCase(caseId);
            Navigator.goTo(Screen.CRIME_SCENE);
            return true;
        } catch (GameException e) {
            Dialogs.gameError(e);
        } catch (IOException e) {
            Dialogs.unexpected("The investigation could not be started", e);
        }
        return false;
    }
}

// ======================================================================
// ui/CaseSelectionScreen.java
// ======================================================================
/**
 * CaseSelectionScreen - three case cards (locked / unlocked / solved) with a Play button.
 */
class CaseSelectionScreen extends Backdrop {

    private static final int CARD_WIDTH = 334;

    private final GameContext context = GameContext.get();

    public CaseSelectionScreen() {
        super("/images/backgrounds/office_blur.jpg", new BorderLayout(), false, 120);
        Detective player = context.getCurrentPlayer().orElse(null);
        String who = player == null ? "" : "Detective " + player.getName() + "  |  " + player.getRank().getTitle();
        add(new TopBar("<  Back", e -> Navigator.goTo(Screen.MAIN_MENU), who), BorderLayout.NORTH);

        JPanel content = Ui.transparent(null);
        content.setLayout(new BoxLayout(content, BoxLayout.Y_AXIS));
        JComponent title = Ui.title("SELECT A CASE", 38);
        title.setAlignmentX(Component.CENTER_ALIGNMENT);
        JComponent sub = Ui.muted("Solve each case to unlock the next file.");
        sub.setAlignmentX(Component.CENTER_ALIGNMENT);
        content.add(title);
        content.add(Box.createVerticalStrut(8));
        content.add(sub);
        content.add(Box.createVerticalStrut(14));

        JPanel cards = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 22, 0));
        for (CrimeCase crimeCase : context.getCaseRepository().getAll()) {
            cards.add(buildCard(crimeCase, player));
        }
        cards.setAlignmentX(Component.CENTER_ALIGNMENT);
        content.add(cards);

        JPanel centre = Ui.transparent(new GridBagLayout());
        content.setBorder(BorderFactory.createEmptyBorder(6, 16, 16, 16));
        centre.add(content);
        javax.swing.JScrollPane scroll = new javax.swing.JScrollPane(centre,
                javax.swing.ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                javax.swing.ScrollPaneConstants.HORIZONTAL_SCROLLBAR_AS_NEEDED);
        scroll.setOpaque(false);
        scroll.getViewport().setOpaque(false);
        scroll.setBorder(null);
        scroll.getVerticalScrollBar().setUnitIncrement(24);
        scroll.getHorizontalScrollBar().setUnitIncrement(24);
        add(scroll, BorderLayout.CENTER);
    }

    private JComponent buildCard(CrimeCase crimeCase, Detective player) {
        CaseStatus status = CaseStatus.LOCKED;
        int best = 0;
        if (player != null) {
            CaseProgress progress = context.getPlayerService().getProgress(player.getName(), crimeCase.getId());
            status = progress.getStatus();
            best = progress.getBestScore();
        }
        final CaseStatus state = status;

        Card card = new Card(null).withFill(Palette.alpha(Palette.NAVY, 228)).withPadding(16, 17, 17, 17)
                .withEntrance(120 + 140 * (int) crimeCase.getNumber());
        card.setLayout(new BoxLayout(card, BoxLayout.Y_AXIS));
        if (state == CaseStatus.SOLVED) {
            card.withOutline(Palette.alpha(Palette.GREEN, 190));
        } else if (state == CaseStatus.LOCKED) {
            card.withOutline(Palette.alpha(Palette.MUTED, 90));
        }

        add(card, centre(Ui.label(crimeCase.getNumberLabel(), Palette.sans(Font.BOLD, 12), Palette.gold)));
        add(card, centre(Ui.label(crimeCase.getTitle().toUpperCase(), Palette.serif(Font.BOLD, 19), Palette.gold)));
        card.add(Box.createVerticalStrut(12));

        ImageFrame cover = new ImageFrame(crimeCase.getCoverImage(), 300, 150, 5, true, state == CaseStatus.LOCKED)
                .withHoverZoom();
        if (state == CaseStatus.LOCKED) {
            cover.withStamp("LOCKED", new Color(0xD85A66), -12, 36);
        } else if (state == CaseStatus.SOLVED) {
            cover.withStamp("CASE CLOSED", Palette.GREEN, -10, 28);
        }
        add(card, centre(cover));
        card.add(Box.createVerticalStrut(12));

        JPanel badges = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 8, 0));
        badges.add(Ui.difficultyBadge(crimeCase.getDifficulty()));
        badges.add(Ui.statusBadge(state));
        badges.setMaximumSize(new Dimension(Integer.MAX_VALUE, 30));
        add(card, centre(badges));
        card.add(Box.createVerticalStrut(10));

        add(card, centre(Ui.label("Location: " + crimeCase.getLocation(), Palette.sans(Font.PLAIN, 13), Palette.MUTED)));
        card.add(Box.createVerticalStrut(8));
        add(card, centre(Ui.wrappedCentered(crimeCase.getSummary(), 296, Palette.sans(Font.PLAIN, 14), Palette.TEXT)));
        card.add(Box.createVerticalStrut(8));
        String completion = state == CaseStatus.SOLVED ? "Completed  |  Best score " + best
                : state == CaseStatus.LOCKED ? "Solve the previous case to unlock" : "Not yet solved";
        add(card, centre(Ui.label(completion, Palette.sans(Font.PLAIN, 12), Palette.MUTED)));
        card.add(Box.createVerticalGlue());
        card.add(Box.createVerticalStrut(16));

        GameButton play = new GameButton(state == CaseStatus.LOCKED ? "LOCKED"
                : state == CaseStatus.SOLVED ? "PLAY AGAIN" : "PLAY",
                state == CaseStatus.LOCKED ? GameButton.Style.NORMAL : GameButton.Style.PRIMARY);
        play.setEnabled(state != CaseStatus.LOCKED);
        play.setMaximumSize(new Dimension(Integer.MAX_VALUE, 46));
        play.setPreferredSize(new Dimension(300, 46));
        play.addActionListener(e -> CaseLauncher.start(crimeCase.getId()));
        add(card, centre(play));

        card.setPreferredSize(new Dimension(CARD_WIDTH, 456));
        return card;
    }

    private static JComponent centre(JComponent component) {
        component.setAlignmentX(Component.CENTER_ALIGNMENT);
        return component;
    }

    private static void add(JPanel panel, JComponent component) {
        panel.add(component);
    }

    @SuppressWarnings("unused")
    private static JPanel spacer(int height) {
        JPanel p = Ui.transparent(null);
        p.setBorder(BorderFactory.createEmptyBorder(height, 0, 0, 0));
        return p;
    }
}

// ======================================================================
// ui/CaseSolvedScreen.java
// ======================================================================
/**
 * CaseSolvedScreen - the victory screen: stats, the score breakdown, the grade, the ending text
 * and any new achievements. The score counts up when the screen opens.
 */
class CaseSolvedScreen extends Backdrop implements ScreenController {

    private final GameContext context = GameContext.get();
    private final VerdictResult result = context.getLastVerdict();
    private final JLabel scoreLabel = Ui.label("0", Palette.serif(Font.BOLD, 46), Palette.gold);
    private CrimeCase crimeCase;
    private CrimeCase nextCase;
    private Timer countUp;

    public CaseSolvedScreen() {
        super("/images/backgrounds/success.jpg", new GridBagLayout(), false, 95);
        if (result != null && result.isSolved()) {
            crimeCase = context.getCaseRepository().find(result.getCaseId()).orElse(null);
        }
        if (crimeCase == null) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        Detective player = context.getCurrentPlayer().orElse(null);

        // banner
        JLabel banner = Ui.label("CASE SOLVED!", Palette.serif(Font.BOLD, 40), Palette.gold);
        banner.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(Palette.gold, 2, true),
                BorderFactory.createEmptyBorder(6, 34, 6, 34)));
        JPanel bannerRow = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
        bannerRow.add(banner);
        JLabel caseTitle = Ui.label(crimeCase.getNumberLabel() + "  -  " + crimeCase.getTitle().toUpperCase(),
                Palette.serif(Font.BOLD, 20), Palette.TEXT);
        JPanel titleRow = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
        titleRow.add(caseTitle);

        // stats
        JPanel stats = Ui.transparent(new GridBagLayout());
        String[][] statRows = {
                {"Case", crimeCase.getTitle()},
                {"Culprit", result.getAccusedName()},
                {"Time taken", InvestigationClock.format(result.getElapsedSeconds())
                        + "   (par " + crimeCase.getDifficulty().getParMinutes() + ":00)"},
                {"Evidence collected", result.getEvidenceCollected() + " / " + result.getEvidenceTotal()},
                {"Investigation accuracy", result.getAccuracy() + " %"},
                {"Detective rank", player == null ? "-" : player.getRank().getTitle()
                        + "   (" + player.getTotalScore() + " career points)"}};
        grid(stats, statRows, 16, false);
        Card statsCard = new Card(new BorderLayout()).withPadding(12, 18, 12, 18);
        statsCard.add(stats, BorderLayout.CENTER);

        // breakdown + grade
        JPanel breakdown = Ui.transparent(new GridBagLayout());
        String[][] raw = result.getScore().toRows().toArray(new String[0][]);
        grid(breakdown, raw, 14, true);
        JLabel grade = Ui.label(result.getGrade(), Palette.serif(Font.BOLD, 54), Palette.gold);
        JPanel gradeBox = Ui.column(0, Ui.kicker("Grade"), grade);
        JPanel scoreBox = Ui.column(0, Ui.kicker("Final score"), scoreLabel);
        JPanel gradeRow = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 36, 0));
        gradeRow.add(gradeBox);
        gradeRow.add(scoreBox);
        Card breakdownCard = new Card(new BorderLayout(0, 8)).withPadding(12, 18, 12, 18);
        breakdownCard.add(Ui.sectionHeader("Score breakdown"), BorderLayout.NORTH);
        breakdownCard.add(breakdown, BorderLayout.CENTER);
        breakdownCard.add(gradeRow, BorderLayout.SOUTH);

        // ending + achievements
        JLabel ending = Ui.wrapped(result.getEnding() + "\n\n" + result.getFeedback(), 410,
                Palette.sans(Font.PLAIN, 14), Palette.TEXT);
        JScrollPane endingScroll = new JScrollPane(ending);
        endingScroll.setOpaque(false);
        endingScroll.getViewport().setOpaque(false);
        endingScroll.setBorder(null);
        endingScroll.getVerticalScrollBar().setUnitIncrement(14);
        JPanel achievements = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 8, 4));
        if (result.getNewAchievements().isEmpty()) {
            achievements.add(Ui.muted("No new achievements this time."));
        } else {
            for (Achievement a : result.getNewAchievements()) {
                JLabel badge = Ui.badge("★ " + a.getTitle(), Palette.alpha(Palette.gold, 50), Palette.gold);
                badge.setToolTipText(a.getDescription());
                achievements.add(badge);
            }
        }
        Card endingCard = new Card(new BorderLayout(0, 8)).withPadding(12, 18, 12, 18);
        endingCard.add(Ui.sectionHeader("Case closed"), BorderLayout.NORTH);
        endingCard.add(endingScroll, BorderLayout.CENTER);
        endingCard.add(Ui.column(4, Ui.kicker("New achievements"), achievements), BorderLayout.SOUTH);

        JPanel middle = Ui.transparent(new GridBagLayout());
        GridBagConstraints m = new GridBagConstraints();
        m.fill = GridBagConstraints.BOTH;
        m.weighty = 1;
        m.weightx = 0.5;
        m.insets = new Insets(0, 0, 0, 8);
        middle.add(breakdownCard, m);
        m.gridx = 1;
        m.insets = new Insets(0, 8, 0, 0);
        middle.add(endingCard, m);

        // buttons
        Optional<CrimeCase> next = context.getCaseRepository().next(crimeCase.getId());
        GameButton nextButton = new GameButton("ALL CASES CLOSED", GameButton.Style.PRIMARY);
        if (next.isPresent() && player != null
                && context.getPlayerService().getStatus(player.getName(), next.get().getId()) != CaseStatus.LOCKED) {
            nextCase = next.get();
            nextButton.setText("NEXT CASE: " + nextCase.getTitle().toUpperCase());
            nextButton.addActionListener(e -> CaseLauncher.start(nextCase.getId()));
        } else {
            nextButton.setEnabled(false);
        }
        GameButton summary = new GameButton("Case Summary");
        summary.addActionListener(e -> {
            context.setFocusedCaseId(crimeCase.getId());
            context.endSession();
            Navigator.goTo(Screen.CASE_FILES);
        });
        GameButton menu = new GameButton("Main Menu");
        menu.addActionListener(e -> {
            context.endSession();
            Navigator.goTo(Screen.MAIN_MENU);
        });
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        buttons.add(menu);
        buttons.add(summary);
        buttons.add(nextButton);

        JPanel content = Ui.transparent(new BorderLayout(0, 12));
        JPanel top = Ui.column(8, bannerRow, titleRow, statsCard);
        content.add(top, BorderLayout.NORTH);
        content.add(middle, BorderLayout.CENTER);
        content.add(buttons, BorderLayout.SOUTH);
        content.setBorder(BorderFactory.createEmptyBorder(22, 0, 22, 40));

        // The left third of the picture stays visible.
        GridBagConstraints g = new GridBagConstraints();
        g.fill = GridBagConstraints.BOTH;
        g.weighty = 1;
        g.weightx = 0.30;
        add(Ui.transparent(null), g);
        g.gridx = 1;
        g.weightx = 0.70;
        add(content, g);
    }

    private static void grid(JPanel panel, String[][] rows, float size, boolean colourValues) {
        GridBagConstraints c = new GridBagConstraints();
        c.anchor = GridBagConstraints.WEST;
        c.insets = new Insets(4, 0, 4, 24);
        for (int i = 0; i < rows.length; i++) {
            c.gridy = i;
            c.gridx = 0;
            c.weightx = 0;
            panel.add(colourValues ? Ui.label(rows[i][0], Palette.sans(Font.PLAIN, size), Palette.MUTED)
                    : Ui.kicker(rows[i][0]), c);
            c.gridx = 1;
            c.weightx = 1;
            Color colour = !colourValues ? Palette.TEXT
                    : rows[i][1].startsWith("-") ? new Color(0xF08A8A) : Palette.gold;
            panel.add(Ui.label(rows[i][1], Palette.sans(Font.BOLD, size), colour), c);
        }
    }

    @Override
    public void onShow() {
        if (result == null || crimeCase == null) {
            return;
        }
        AudioManager.get().play(AudioManager.Sfx.SUCCESS);
        final int target = result.getScore().getTotal();
        final long start = System.currentTimeMillis();
        countUp = new Timer(30, null);
        countUp.addActionListener(e -> {
            double t = Math.min(1.0, (System.currentTimeMillis() - start) / 1600.0);
            double eased = 1 - Math.pow(1 - t, 3);
            scoreLabel.setText(String.valueOf(Math.round(target * eased)));
            if (t >= 1.0) {
                countUp.stop();
            }
        });
        countUp.start();
        if (result.getUnlockedCaseId() != null) {
            context.getCaseRepository().find(result.getUnlockedCaseId()).ifPresent(c ->
                    Navigator.toast("New case unlocked: " + c.getTitle(), "success"));
        }
    }

    @Override
    public void onHide() {
        if (countUp != null) {
            countUp.stop();
        }
    }
}

// ======================================================================
// ui/ContinueGameScreen.java
// ======================================================================
/**
 * ContinueGameScreen - shows the saved investigation (case, score, time, progress, collected
 * evidence) read from data/progress.txt, and lets the player continue or delete it.
 */
class ContinueGameScreen extends Backdrop {

    private final GameContext context = GameContext.get();
    private final Card card = new Card(new BorderLayout(0, 14)).withPadding(26, 32, 22, 32);
    private final JPanel body = Ui.transparent(new BorderLayout(0, 14));
    private final GameButton continueButton = new GameButton("CONTINUE INVESTIGATION", GameButton.Style.PRIMARY);
    private final GameButton deleteButton = new GameButton("Delete Save");

    public ContinueGameScreen() {
        super("/images/backgrounds/office_blur.jpg", new BorderLayout(), false, 120);
        add(new TopBar("<  Back", e -> Navigator.goTo(Screen.MAIN_MENU), null), BorderLayout.NORTH);

        continueButton.addActionListener(e -> onContinue());
        deleteButton.addActionListener(e -> onDelete());
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        buttons.add(deleteButton);
        buttons.add(continueButton);

        card.add(Ui.title("CONTINUE INVESTIGATION", 30), BorderLayout.NORTH);
        card.add(body, BorderLayout.CENTER);
        card.add(buttons, BorderLayout.SOUTH);
        card.setPreferredSize(new java.awt.Dimension(900, 520));

        JPanel centre = Ui.transparent(new GridBagLayout());
        centre.add(card);
        add(centre, BorderLayout.CENTER);

        Optional<InvestigationState> save = Optional.empty();
        try {
            if (context.getCurrentPlayer().isPresent()) {
                save = context.peekSavedGame();
            }
        } catch (GameException e) {
            Dialogs.gameError(e);
        } catch (IOException e) {
            Dialogs.unexpected("The save file could not be read", e);
        }
        show(save.orElse(null));
    }

    private void show(InvestigationState state) {
        body.removeAll();
        CrimeCase crimeCase = state == null ? null : context.getCaseRepository().find(state.getCaseId()).orElse(null);
        boolean hasSave = crimeCase != null;
        continueButton.setEnabled(hasSave);
        deleteButton.setEnabled(hasSave);
        if (!hasSave) {
            body.add(Ui.wrapped(context.getCurrentPlayer().isEmpty()
                    ? "No detective profile is selected. Create one from the main menu."
                    : "No saved investigation was found for this detective. Start a new case from the main menu.",
                    600, Palette.sans(Font.PLAIN, 16), Palette.MUTED), BorderLayout.NORTH);
            body.revalidate();
            body.repaint();
            return;
        }
        Detective player = context.getCurrentPlayer().orElseThrow();
        InvestigationService preview = new InvestigationService(crimeCase, state, context.getSettings().getDifficulty(),
                context.getScoreCalculator(), context.getPlayerService());

        JPanel details = Ui.transparent(new GridBagLayout());
        GridBagConstraints c = new GridBagConstraints();
        c.anchor = GridBagConstraints.WEST;
        c.insets = new Insets(5, 0, 5, 24);
        String[][] rows = {
                {"Player", player.getName() + "  (" + player.getRank().getTitle() + ")"},
                {"Current case", crimeCase.getNumberLabel() + " - " + crimeCase.getTitle()},
                {"Last played", state.getLastPlayed().format(DateTimeFormatter.ofPattern("d MMMM yyyy, HH:mm"))},
                {"Current score", preview.getRunningScore() + " pts   |   career " + player.getTotalScore() + " pts"},
                {"Time spent", InvestigationClock.format(state.getElapsedSeconds())},
                {"Accusations used", String.valueOf(state.getAttemptsUsed())}};
        for (int i = 0; i < rows.length; i++) {
            c.gridy = i;
            c.gridx = 0;
            details.add(Ui.kicker(rows[i][0]), c);
            c.gridx = 1;
            details.add(Ui.label(rows[i][1], Palette.sans(Font.PLAIN, 15), Palette.TEXT), c);
        }
        JPanel top = Ui.transparent(new BorderLayout(24, 0));
        top.add(new ImageFrame(crimeCase.getCoverImage(), 230, 150, 5, true, false), BorderLayout.WEST);
        top.add(details, BorderLayout.CENTER);

        int percent = preview.getProgressPercent();
        Ui.Meter meter = new Ui.Meter(600, 10);
        meter.setValue(percent / 100.0);
        JLabel progress = Ui.label("INVESTIGATION PROGRESS  " + percent + "%   |   EVIDENCE "
                + state.getCollectedEvidence().size() + "/" + crimeCase.getEvidence().size()
                + "   |   CONNECTIONS " + state.getFoundConnections().size() + "/" + crimeCase.getConnections().size(),
                Palette.sans(Font.BOLD, 12), Palette.gold);

        JPanel evidence = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 8, 0));
        for (String id : state.getCollectedEvidence()) {
            crimeCase.findEvidence(id).ifPresent(e -> {
                ImageFrame slot = new ImageFrame(e.getImagePath(), 64, 64, 4, true, false);
                slot.setToolTipText(e.getName());
                evidence.add(slot);
            });
        }
        if (state.getCollectedEvidence().isEmpty()) {
            evidence.add(Ui.muted("None yet."));
        }
        JPanel lower = Ui.column(10, progress, meter, Ui.kicker("Collected evidence"), evidence);

        body.add(top, BorderLayout.NORTH);
        body.add(lower, BorderLayout.CENTER);
        body.setBorder(BorderFactory.createEmptyBorder(4, 0, 0, 0));
        body.revalidate();
        body.repaint();
    }

    private void onContinue() {
        try {
            context.continueSavedGame();
            Navigator.goTo(Screen.CRIME_SCENE);
        } catch (GameException e) {
            Dialogs.gameError(e);
            show(null);
        } catch (IOException e) {
            Dialogs.unexpected("The saved game could not be loaded", e);
        }
    }

    private void onDelete() {
        if (!Dialogs.confirm("Delete saved game?", "This permanently deletes the saved investigation. "
                + "Solved cases and scores are kept.", "Delete Save")) {
            return;
        }
        try {
            context.deleteSavedGame();
            Navigator.toast("Saved game deleted.", "info");
            show(null);
        } catch (IOException e) {
            Dialogs.unexpected("The saved game could not be deleted", e);
        }
    }
}

// ======================================================================
// ui/CrimeSceneScreen.java
// ======================================================================
/**
 * CrimeSceneScreen - the first investigation screen: a picture of the scene with pulsing
 * hotspots (one per piece of evidence), the objectives and the inventory on the right.
 * Clicking a hotspot opens the evidence file.
 */
class CrimeSceneScreen extends JPanel implements ScreenController {

    private final InvestigationService session = GameContext.get().getSession().orElse(null);
    private final InvestigationHeader header = new InvestigationHeader(Screen.CRIME_SCENE);
    private final JPanel objectivesBox = Ui.transparent(null);
    private final JPanel inventoryBox = Ui.transparent(new java.awt.GridLayout(0, 4, 8, 8));
    private final JLabel foundLabel = Ui.label("", Palette.sans(Font.BOLD, 13), Palette.gold);
    private SceneCanvas canvas;

    public CrimeSceneScreen() {
        super(new BorderLayout());
        setOpaque(true);
        setBackground(Palette.BLACK);
        if (session == null) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        CrimeCase crimeCase = session.getCrimeCase();
        header.setHintHandler(this::showHint);
        add(header, BorderLayout.NORTH);

        canvas = new SceneCanvas(crimeCase);
        JPanel sceneFrame = new JPanel(new BorderLayout());
        sceneFrame.setBackground(new Color(5, 8, 12));
        sceneFrame.setBorder(BorderFactory.createLineBorder(Palette.alpha(Palette.goldWarm, 160), 2));
        sceneFrame.add(canvas, BorderLayout.CENTER);

        // right-hand panel
        objectivesBox.setLayout(new BoxLayout(objectivesBox, BoxLayout.Y_AXIS));
        JPanel side = Ui.transparent(null);
        side.setLayout(new BoxLayout(side, BoxLayout.Y_AXIS));
        side.add(Ui.column(4, Ui.kicker("Crime scene"),
                Ui.wrapped(crimeCase.getSceneName(), 270, Palette.serif(Font.BOLD, 19), Palette.gold)));
        side.add(Box.createVerticalStrut(12));
        side.add(Ui.column(6, Ui.sectionHeader("Objectives"), objectivesBox));
        side.add(Box.createVerticalStrut(10));
        side.add(Ui.column(6, Ui.sectionHeader("Inventory"), foundLabel, inventoryBox));
        side.add(Box.createVerticalGlue());

        GameButton interrogate = new GameButton("Interrogate Suspects", GameButton.Style.PRIMARY);
        interrogate.addActionListener(e -> Navigator.goTo(Screen.INTERROGATION));
        GameButton board = new GameButton("Evidence Board");
        board.addActionListener(e -> Navigator.goTo(Screen.EVIDENCE_BOARD));
        GameButton verdict = new GameButton("Final Verdict");
        verdict.addActionListener(e -> Navigator.goTo(Screen.VERDICT));
        GameButton briefing = new GameButton("Case Briefing");
        briefing.addActionListener(e -> showBriefing());
        JPanel buttons = Ui.transparent(new java.awt.GridLayout(0, 1, 0, 8));
        buttons.add(interrogate);
        buttons.add(board);
        buttons.add(verdict);
        buttons.add(briefing);

        Card sideCard = new Card(new BorderLayout(0, 10)).withPadding(16, 16, 16, 16);
        JScrollPane sideScroll = new JScrollPane(side, ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        sideScroll.setOpaque(false);
        sideScroll.getViewport().setOpaque(false);
        sideScroll.setBorder(null);
        sideScroll.getVerticalScrollBar().setUnitIncrement(14);
        sideCard.add(sideScroll, BorderLayout.CENTER);
        sideCard.add(buttons, BorderLayout.SOUTH);
        sideCard.setPreferredSize(new Dimension(330, 100));

        JPanel body = Ui.transparent(new BorderLayout(14, 0));
        body.setBorder(BorderFactory.createEmptyBorder(12, 14, 14, 14));
        body.add(sceneFrame, BorderLayout.CENTER);
        body.add(sideCard, BorderLayout.EAST);
        add(body, BorderLayout.CENTER);
        refresh();
    }

    @Override
    public void onShow() {
        if (session != null && GameContext.get().consumeBriefing()) {
            SwingUtilities.invokeLater(this::showBriefing);
        }
    }

    @Override
    public void onHide() {
        if (canvas != null) {
            canvas.stopAnimation();
        }
    }

    // ------------------------------------------------------------------ actions

    private void openEvidence(Evidence evidence) {
        AudioManager.get().play(AudioManager.Sfx.PAGE);
        EvidenceDetailPanel.show(evidence, session, this::refresh);
    }

    private void showHint(InvestigationService.Hint hint) {
        if (hint.getEvidenceToHighlight() != null && canvas.flash(hint.getEvidenceToHighlight())) {
            Navigator.toast("Hint: " + hint.getText(), "info");
        } else {
            Dialogs.info("Detective's hint", hint.getText());
        }
    }

    /** Updates hotspots, objectives and the inventory after anything changed. */
    private void refresh() {
        InvestigationState state = session.getState();
        CrimeCase crimeCase = session.getCrimeCase();
        canvas.repaint();
        int found = state.getCollectedEvidence().size();
        int total = crimeCase.getEvidence().size();
        foundLabel.setText("Evidence found: " + found + " / " + total);

        objectivesBox.removeAll();
        int questioned = 0;
        for (Suspect suspect : crimeCase.getSuspects()) {
            if (suspect.getDialogue().stream().anyMatch(d -> state.isAsked(d.getId()))) {
                questioned++;
            }
        }
        addObjective("Collect all evidence (" + found + "/" + total + ")", found == total);
        addObjective("Analyse evidence in the lab (" + state.getAnalyzedEvidence().size() + "/" + total + ")",
                state.getAnalyzedEvidence().size() == total);
        addObjective("Question every suspect (" + questioned + "/" + crimeCase.getSuspects().size() + ")",
                questioned == crimeCase.getSuspects().size());
        addObjective("Connect clues on the board (" + state.getFoundConnections().size() + "/"
                + crimeCase.getConnections().size() + ")",
                state.getFoundConnections().size() == crimeCase.getConnections().size());
        addObjective("Name the culprit with proof", false);
        objectivesBox.revalidate();
        objectivesBox.repaint();

        inventoryBox.removeAll();
        for (Evidence evidence : crimeCase.getEvidence()) {
            if (state.isCollected(evidence.getId())) {
                ImageFrame slot = new ImageFrame(evidence.getImagePath(), 56, 56, 4, true, false);
                slot.setToolTipText(evidence.getName() + (state.isAnalyzed(evidence.getId()) ? "  (analysed)" : ""));
                slot.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
                slot.addMouseListener(new MouseAdapter() {
                    @Override
                    public void mouseClicked(MouseEvent e) {
                        openEvidence(evidence);
                    }
                });
                inventoryBox.add(slot);
            }
        }
        for (int i = found; i < total; i++) {
            JLabel empty = Ui.label("?", Palette.sans(Font.BOLD, 18), Palette.MUTED);
            empty.setHorizontalAlignment(JLabel.CENTER);
            empty.setPreferredSize(new Dimension(56, 56));
            empty.setBorder(BorderFactory.createLineBorder(Palette.alpha(Palette.MUTED, 90)));
            inventoryBox.add(empty);
        }
        inventoryBox.revalidate();
        inventoryBox.repaint();
        header.refresh();
    }

    private void addObjective(String text, boolean done) {
        JLabel label = Ui.wrapped((done ? "✔  " : "○  ") + text, 270, Palette.sans(Font.PLAIN, 13),
                done ? Palette.GREEN : Palette.TEXT);
        label.setBorder(BorderFactory.createEmptyBorder(2, 0, 2, 0));
        label.setAlignmentX(LEFT_ALIGNMENT);
        objectivesBox.add(label);
    }

    /** The case briefing overlay (shown automatically when a case starts). */
    private void showBriefing() {
        CrimeCase crimeCase = session.getCrimeCase();
        JLabel briefing = Ui.wrapped("", 660, Palette.sans(Font.PLAIN, 15), Palette.TEXT);
        briefing.setPreferredSize(new Dimension(660, 130));
        JPanel objectives = Ui.transparent(null);
        objectives.setLayout(new BoxLayout(objectives, BoxLayout.Y_AXIS));
        objectives.add(Ui.kicker("Your objectives"));
        for (String objective : crimeCase.getObjectives()) {
            JLabel line = Ui.wrapped("○  " + objective, 660, Palette.sans(Font.PLAIN, 13), Palette.TEXT);
            line.setAlignmentX(LEFT_ALIGNMENT);
            objectives.add(line);
        }
        GameButton begin = new GameButton("BEGIN INVESTIGATION", GameButton.Style.PRIMARY);
        JPanel beginRow = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 0, 0));
        beginRow.add(begin);

        Card panel = new Card(new BorderLayout(0, 10)).withFill(Palette.NAVY).withOutline(Palette.goldWarm)
                .withPadding(24, 26, 20, 26);
        JPanel head = Ui.column(8,
                new ImageFrame(crimeCase.getCoverImage(), 660, 170, 5, true, false),
                Ui.kicker(crimeCase.getNumberLabel() + "  |  " + crimeCase.getDifficulty().getLabel()),
                Ui.title(crimeCase.getTitle().toUpperCase(), 30),
                Ui.wrapped(crimeCase.getLocation() + "   |   Victim: " + crimeCase.getVictim(), 660,
                        Palette.sans(Font.PLAIN, 13), Palette.MUTED));
        panel.add(head, BorderLayout.NORTH);
        panel.add(Ui.column(10, briefing, objectives), BorderLayout.CENTER);
        panel.add(beginRow, BorderLayout.SOUTH);

        JComponent overlay = Navigator.showOverlay(panel);
        Timer typing = Ui.typewriter(text -> Ui.setWrapped(briefing, text, 660), crimeCase.getBriefing(), 2, null);
        begin.addActionListener(e -> {
            typing.stop();
            Navigator.closeOverlay(overlay);
        });
    }

    // ------------------------------------------------------------------ the scene picture

    /** Draws the scene and its pulsing hotspots in logical 1600 x 900 coordinates. */
    private final class SceneCanvas extends LogicalCanvas {
        private final BufferedImage picture;
        private final CrimeCase crimeCase;
        private final Map<String, Long> flashUntil = new HashMap<>();
        private final Timer animation;
        private final double[][] motes = Fx.seeds(40, 5);
        private final BufferedImage dot = Fx.softDot(new Color(0xFFE3A8));
        private Evidence hover;

        private SceneCanvas(CrimeCase crimeCase) {
            this.crimeCase = crimeCase;
            this.picture = ResourceLoader.image(crimeCase.getSceneImage());
            animation = new Timer(33, e -> repaint());
            addMouseMotionListener(new MouseAdapter() {
                @Override
                public void mouseMoved(MouseEvent e) {
                    Evidence over = hit(e);
                    if (over != hover) {
                        hover = over;
                        if (over != null) {
                            AudioManager.get().play(AudioManager.Sfx.HOVER);
                        }
                        setCursor(Cursor.getPredefinedCursor(over != null ? Cursor.HAND_CURSOR : Cursor.DEFAULT_CURSOR));
                    }
                }
            });
            addMouseListener(new MouseAdapter() {
                @Override
                public void mouseClicked(MouseEvent e) {
                    Evidence over = hit(e);
                    if (over != null) {
                        openEvidence(over);
                    }
                }

                @Override
                public void mouseExited(MouseEvent e) {
                    hover = null;
                }
            });
        }

        @Override
        public void addNotify() {
            super.addNotify();
            animation.start();
        }

        @Override
        public void removeNotify() {
            animation.stop();
            super.removeNotify();
        }

        void stopAnimation() {
            animation.stop();
        }

        /** Makes a hotspot grow and shrink for two seconds (used by hints). */
        boolean flash(String evidenceId) {
            if (crimeCase.findEvidence(evidenceId).isEmpty()) {
                return false;
            }
            flashUntil.put(evidenceId, System.currentTimeMillis() + 2100);
            return true;
        }

        private Evidence hit(MouseEvent e) {
            Point2D p = toLogical(e.getPoint());
            Evidence best = null;
            double bestDistance = 36;
            for (Evidence evidence : crimeCase.getEvidence()) {
                double d = p.distance(evidence.getHotspotX(), evidence.getHotspotY());
                if (d < bestDistance) {
                    bestDistance = d;
                    best = evidence;
                }
            }
            return best;
        }

        @Override
        protected void paintLogical(Graphics2D g) {
            g.drawImage(picture, 0, 0, LOGICAL_WIDTH, LOGICAL_HEIGHT, null);
            paintAtmosphere(g);
            InvestigationState state = session.getState();
            long now = System.currentTimeMillis();
            double pulse = (Math.sin(now / 900.0 * Math.PI) + 1) / 2.0;       // 0..1, one beat per 1.8 s
            for (Evidence evidence : crimeCase.getEvidence()) {
                boolean collected = state.isCollected(evidence.getId());
                Color colour = collected ? Palette.GREEN : new Color(0xD8B676);
                double x = evidence.getHotspotX();
                double y = evidence.getHotspotY();
                double zoom = 1.0;
                Long until = flashUntil.get(evidence.getId());
                if (until != null) {
                    if (until < now) {
                        flashUntil.remove(evidence.getId());
                    } else {
                        zoom = 1.0 + 0.8 * Math.abs(Math.sin((until - now) / 260.0 * Math.PI));
                    }
                }
                double glowRadius = 46 * (collected ? 1.0 : 1.0 + 0.25 * pulse) * zoom;
                g.setPaint(new RadialGradientPaint(new Point2D.Double(x, y), (float) glowRadius,
                        new float[]{0f, 1f}, new Color[]{
                        new Color(colour.getRed(), colour.getGreen(), colour.getBlue(), collected ? 64 : 140),
                        new Color(colour.getRed(), colour.getGreen(), colour.getBlue(), 0)}));
                g.fill(new Ellipse2D.Double(x - glowRadius, y - glowRadius, glowRadius * 2, glowRadius * 2));

                double ring = 27 * zoom;
                boolean hovered = evidence == hover;
                g.setColor(new Color(11, 16, 23, 90));
                g.fill(new Ellipse2D.Double(x - ring, y - ring, ring * 2, ring * 2));
                g.setColor(colour);
                g.setStroke(new BasicStroke(hovered ? 5f : 3.5f));
                g.draw(new Ellipse2D.Double(x - ring, y - ring, ring * 2, ring * 2));
                if (!collected) {
                    // two sonar ripples spreading out from every clue that is still hidden
                    for (int k = 0; k < 2; k++) {
                        double phase = ((now / 2200.0) + k * 0.5) % 1.0;
                        double r = ring + 46 * phase;
                        g.setColor(new Color(colour.getRed(), colour.getGreen(), colour.getBlue(), (int) (150 * (1 - phase))));
                        g.setStroke(new BasicStroke(2.4f));
                        g.draw(new Ellipse2D.Double(x - r, y - r, r * 2, r * 2));
                    }
                }
                if (hovered) {
                    // rotating dashed ring around the clue under the mouse
                    g.setColor(new Color(0xF6E3B4));
                    g.setStroke(new BasicStroke(2.2f, BasicStroke.CAP_BUTT, BasicStroke.JOIN_MITER, 10f,
                            new float[]{9f, 7f}, (now / 35f) % 16f));
                    double outer = ring + 9;
                    g.draw(new Ellipse2D.Double(x - outer, y - outer, outer * 2, outer * 2));
                }

                // magnifying glass
                g.setColor(new Color(0xF6E3B4));
                g.setStroke(new BasicStroke(2.6f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
                g.draw(new Ellipse2D.Double(x - 11, y - 11, 16, 16));
                g.setStroke(new BasicStroke(3.2f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
                g.drawLine((int) x + 3, (int) y + 3, (int) x + 11, (int) y + 11);

                if (hovered) {
                    paintTag(g, evidence.getSceneObject(), x, y - 52);
                }
            }
        }

        /** Vignette, a flickering lamp-light and floating dust over the scene picture. */
        private void paintAtmosphere(Graphics2D g) {
            double t = Fx.seconds();
            double flicker = 0.5 + 0.25 * Math.sin(t * 7.3) + 0.15 * Math.sin(t * 13.1 + 1) + 0.1 * Math.sin(t * 2.1);
            g.setPaint(new RadialGradientPaint(new Point2D.Double(LOGICAL_WIDTH / 2.0, LOGICAL_HEIGHT / 2.0),
                    (float) (LOGICAL_WIDTH * 0.62), new float[]{0.4f, 1f},
                    new Color[]{new Color(255, 200, 120, (int) (10 + 14 * flicker)), new Color(0, 0, 0, 150)}));
            g.fillRect(0, 0, LOGICAL_WIDTH, LOGICAL_HEIGHT);
            for (double[] m : motes) {
                double rise = (m[1] - t * (0.008 + 0.014 * m[2])) % 1.0;
                if (rise < 0) {
                    rise += 1.0;
                }
                double x = (m[0] + 0.012 * Math.sin(t * (0.4 + m[2]) + m[3] * 6.28)) * LOGICAL_WIDTH;
                double y = rise * LOGICAL_HEIGHT;
                double size = 6 + 16 * m[4];
                float alpha = (float) (0.10 + 0.45 * (0.5 + 0.5 * Math.sin(t * (1 + m[2]) + m[3] * 6.28)));
                g.setComposite(java.awt.AlphaComposite.SrcOver.derive(alpha));
                g.drawImage(dot, (int) (x - size / 2), (int) (y - size / 2), (int) size, (int) size, null);
            }
            g.setComposite(java.awt.AlphaComposite.SrcOver);
        }

        private void paintTag(Graphics2D g, String text, double cx, double cy) {
            g.setFont(Palette.sans(Font.BOLD, 15));
            FontMetrics fm = g.getFontMetrics();
            int w = fm.stringWidth(text) + 24;
            int h = fm.getHeight() + 10;
            double x = Math.max(8, Math.min(LOGICAL_WIDTH - w - 8, cx - w / 2.0));
            double y = Math.max(8, cy - h / 2.0);
            g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
            g.setColor(new Color(11, 16, 23, 235));
            g.fill(new RoundRectangle2D.Double(x, y, w, h, 8, 8));
            g.setColor(Palette.gold);
            g.setStroke(new BasicStroke(1.5f));
            g.draw(new RoundRectangle2D.Double(x, y, w, h, 8, 8));
            g.drawString(text, (float) x + 12, (float) y + 5 + fm.getAscent());
        }
    }
}

// ======================================================================
// ui/Dialogs.java
// ======================================================================
/**
 * Dialogs - styled message and confirmation dialogs.
 *
 * <p>This is the one place where an exception becomes something the player can read:
 * {@link #gameError(GameException)} shows the friendly message of a game rule exception, and
 * {@link #unexpected(String, Exception)} logs the technical details to data/logs/game.log and
 * shows a short apology.</p>
 */
final class Dialogs {

    private static final Logger LOG = GameLogger.get(Dialogs.class);

    private Dialogs() {
    }

    /**
     * Builds (but does not show) a modal dialog in the game style.
     *
     * @param buttons panel with the dialog buttons
     */
    public static JDialog shell(String title, JComponent body, JComponent buttons) {
        JDialog dialog = new JDialog(Navigator.frame(), title, true);
        dialog.setUndecorated(true);
        Card card = new Card(new BorderLayout(0, 14))
                .withFill(Palette.NAVY).withOutline(Palette.goldWarm).withPadding(20, 24, 18, 24);
        card.add(Ui.title(title.toUpperCase(), 18), BorderLayout.NORTH);
        card.add(body, BorderLayout.CENTER);
        card.add(buttons, BorderLayout.SOUTH);
        JPanel root = new JPanel(new BorderLayout());
        root.setBackground(Palette.NAVY);
        root.setBorder(BorderFactory.createLineBorder(Palette.goldWarm, 2));
        root.add(card, BorderLayout.CENTER);
        dialog.setContentPane(root);
        dialog.getRootPane().registerKeyboardAction(e -> dialog.dispose(),
                KeyStroke.getKeyStroke(KeyEvent.VK_ESCAPE, 0), JComponent.WHEN_IN_FOCUSED_WINDOW);
        return dialog;
    }

    /** Positions a dialog in the middle of the game window and shows it. */
    public static void showCentered(JDialog dialog) {
        dialog.pack();
        dialog.setLocationRelativeTo(Navigator.frame());
        dialog.setVisible(true);
    }

    /**
     * Shows a message with several buttons.
     *
     * @return the index of the pressed button, or -1 if the dialog was closed with Esc
     */
    public static int show(String title, String message, String... buttonLabels) {
        final int[] result = {-1};
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        JDialog[] holder = new JDialog[1];
        for (int i = 0; i < buttonLabels.length; i++) {
            final int index = i;
            GameButton button = new GameButton(buttonLabels[i],
                    i == buttonLabels.length - 1 && buttonLabels.length > 1 || buttonLabels.length == 1
                            ? GameButton.Style.PRIMARY : GameButton.Style.NORMAL);
            if (buttonLabels.length > 1) {
                // The first button is the confirmation, the last one cancels: highlight the first.
                button = new GameButton(buttonLabels[i], i == 0 ? GameButton.Style.PRIMARY : GameButton.Style.NORMAL);
            }
            button.addActionListener((ActionEvent e) -> {
                result[0] = index;
                holder[0].dispose();
            });
            buttons.add(button);
        }
        JDialog dialog = shell(title, Ui.wrapped(message, 440, Palette.sans(Font.PLAIN, 14), Palette.TEXT), buttons);
        holder[0] = dialog;
        showCentered(dialog);
        return result[0];
    }

    public static void info(String title, String message) {
        show(title, message, "OK");
    }

    public static void error(String title, String message) {
        AudioManager.get().play(AudioManager.Sfx.WRONG);
        show(title, message, "OK");
    }

    /** A game rule was broken (e.g. an invalid accusation): show its friendly message. */
    public static void gameError(GameException e) {
        LOG.info("Game rule: " + e.getMessage());
        error("Not possible", e.getUserMessage());
    }

    /** An unexpected technical problem: log everything, tell the player briefly. */
    public static void unexpected(String whatFailed, Exception e) {
        LOG.log(Level.SEVERE, whatFailed, e);
        error("Something went wrong", whatFailed + ".\nTechnical details were written to data/logs/game.log.");
    }

    /** @return {@code true} if the player pressed the confirmation button */
    public static boolean confirm(String title, String message, String confirmText) {
        return show(title, message, confirmText, "Cancel") == 0;
    }
}

// ======================================================================
// ui/EvidenceBoardScreen.java
// ======================================================================
/**
 * EvidenceBoardScreen - the cork board. Suspects and found evidence are pinned as photos that can
 * be dragged around. Selecting two items tries to connect them with a red string: a correct
 * deduction stays and adds a sticky note, a wrong one fades away and costs points.
 */
class EvidenceBoardScreen extends JPanel implements ScreenController {

    private static final double[][] SUSPECT_POSITIONS = {{50, 40}, {50, 330}, {50, 620}};
    private static final double[][] EVIDENCE_POSITIONS = {{560, 50}, {900, 40}, {1240, 70}, {640, 470}, {1060, 500}};
    private static final double[] SCENE_POSITION = {300, 610};
    private static final int[] TILT = {-4, 3, -2, 4, -3};

    /** One photo pinned on the board. */
    private static final class PinnedCard {
        private final String id;
        private final String caption;
        private final BufferedImage picture;      // null for an evidence card that is not found yet
        private final int pictureWidth;
        private final int pictureHeight;
        private final boolean interactive;
        private final double rotation;
        private double x;
        private double y;
        private long shakeStart = -1;

        private PinnedCard(String id, String caption, BufferedImage picture, int pictureWidth, int pictureHeight,
                           boolean interactive, double rotation, double[] position) {
            this.id = id;
            this.caption = caption;
            this.picture = picture;
            this.pictureWidth = pictureWidth;
            this.pictureHeight = pictureHeight;
            this.interactive = interactive;
            this.rotation = rotation;
            this.x = position[0];
            this.y = position[1];
        }

        private int width() {
            return pictureWidth + 20;
        }

        private int height() {
            return 10 + pictureHeight + 8 + 38 + 8;
        }
    }

    /** A string between two cards. */
    private static final class Link {
        private final String a;
        private final String b;
        private final boolean correct;
        private final long created = System.currentTimeMillis();
        private final boolean animated;

        private Link(String a, String b, boolean correct, boolean animated) {
            this.a = a;
            this.b = b;
            this.correct = correct;
            this.animated = animated;
        }
    }

    private final InvestigationService session = GameContext.get().getSession().orElse(null);
    private final InvestigationHeader header = new InvestigationHeader(Screen.EVIDENCE_BOARD);
    private final List<PinnedCard> cards = new ArrayList<>();      // last = drawn on top
    private final Map<String, PinnedCard> byId = new HashMap<>();
    private final List<Link> links = new ArrayList<>();
    private final List<String> selection = new ArrayList<>();
    private final JLabel countLabel = Ui.label("", Palette.sans(Font.BOLD, 13), Palette.gold);
    private final JLabel selectionLabel = Ui.wrapped("", 260, Palette.sans(Font.PLAIN, 13), Palette.MUTED);
    private final JPanel notesBox = Ui.transparent(null);
    private BoardCanvas canvas;

    public EvidenceBoardScreen() {
        super(new BorderLayout());
        setOpaque(true);
        setBackground(Palette.BLACK);
        if (session == null) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        add(header, BorderLayout.NORTH);
        buildBoard();
        canvas = new BoardCanvas();

        JPanel boardFrame = new JPanel(new BorderLayout());
        boardFrame.setBackground(new Color(5, 8, 12));
        boardFrame.setBorder(BorderFactory.createLineBorder(Palette.alpha(Palette.goldWarm, 160), 2));
        boardFrame.add(canvas, BorderLayout.CENTER);

        notesBox.setLayout(new BoxLayout(notesBox, BoxLayout.Y_AXIS));
        JPanel notesHolder = Ui.transparent(new BorderLayout());
        notesHolder.add(notesBox, BorderLayout.NORTH);
        JScrollPane notesScroll = new JScrollPane(notesHolder, ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        notesScroll.setOpaque(false);
        notesScroll.getViewport().setOpaque(false);
        notesScroll.setBorder(null);
        notesScroll.getVerticalScrollBar().setUnitIncrement(16);

        GameButton clear = new GameButton("Clear Selection");
        clear.addActionListener(e -> clearSelection());
        JPanel top = Ui.column(6, Ui.sectionHeader("Deductions"), countLabel, selectionLabel);
        Card side = new Card(new BorderLayout(0, 10)).withPadding(16, 16, 16, 16);
        side.add(top, BorderLayout.NORTH);
        side.add(notesScroll, BorderLayout.CENTER);
        JPanel clearRow = Ui.transparent(new java.awt.FlowLayout(java.awt.FlowLayout.RIGHT, 0, 0));
        clearRow.add(clear);
        side.add(clearRow, BorderLayout.SOUTH);
        side.setPreferredSize(new Dimension(330, 100));

        JPanel body = Ui.transparent(new BorderLayout(14, 0));
        body.setBorder(BorderFactory.createEmptyBorder(12, 14, 14, 14));
        body.add(boardFrame, BorderLayout.CENTER);
        body.add(side, BorderLayout.EAST);
        add(body, BorderLayout.CENTER);

        for (ClueConnection connection : session.getFoundConnections()) {
            links.add(new Link(connection.getEndpointA(), connection.getEndpointB(), true, false));
            addNote(connection);
        }
        updateLabels();
    }

    @Override
    public void onHide() {
        if (canvas != null) {
            canvas.stopAnimation();
        }
    }

    // ------------------------------------------------------------------ building

    private void buildBoard() {
        CrimeCase crimeCase = session.getCrimeCase();
        List<Suspect> suspects = crimeCase.getSuspects();
        for (int i = 0; i < suspects.size() && i < SUSPECT_POSITIONS.length; i++) {
            Suspect suspect = suspects.get(i);
            add(new PinnedCard(suspect.getId(), suspect.getName(),
                    Ui.cover(ResourceLoader.image(suspect.getPortraitPath()), 150, 180), 150, 180, true,
                    i % 2 == 0 ? -3 : 2, SUSPECT_POSITIONS[i]));
        }
        add(new PinnedCard("scene", "CRIME SCENE",
                Ui.cover(ResourceLoader.image(crimeCase.getSceneImage()), 230, 130), 230, 130, false, 4, SCENE_POSITION));

        List<Evidence> evidence = crimeCase.getEvidence();
        for (int i = 0; i < evidence.size() && i < EVIDENCE_POSITIONS.length; i++) {
            Evidence item = evidence.get(i);
            if (session.getState().isCollected(item.getId())) {
                add(new PinnedCard(item.getId(), item.getName(),
                        Ui.cover(ResourceLoader.image(item.getImagePath()), 220, 160), 220, 160, true,
                        TILT[i], EVIDENCE_POSITIONS[i]));
            } else {
                add(new PinnedCard("missing-" + item.getId(), "Evidence not found yet", null, 220, 160, false,
                        TILT[i], EVIDENCE_POSITIONS[i]));
            }
        }
    }

    private void add(PinnedCard card) {
        cards.add(card);
        byId.put(card.id, card);
    }

    // ------------------------------------------------------------------ connecting

    private void toggleSelection(String itemId) {
        AudioManager.get().play(AudioManager.Sfx.CLICK);
        if (!selection.remove(itemId)) {
            selection.add(itemId);
        }
        if (selection.size() == 2) {
            String a = selection.get(0);
            String b = selection.get(1);
            selection.clear();
            connect(a, b);
        }
        updateLabels();
        canvas.repaint();
    }

    private void connect(String a, String b) {
        try {
            ConnectionResult result = session.connect(a, b);
            switch (result.getOutcome()) {
                case CORRECT:
                    AudioManager.get().play(AudioManager.Sfx.CONNECT);
                    links.add(new Link(a, b, true, true));
                    session.getCrimeCase().findConnection(a, b).ifPresent(this::addNote);
                    Navigator.toast("Deduction: " + result.getMessage(), "success");
                    break;
                case INCORRECT:
                    AudioManager.get().play(AudioManager.Sfx.WRONG);
                    links.add(new Link(a, b, false, true));
                    byId.get(a).shakeStart = System.currentTimeMillis();
                    byId.get(b).shakeStart = System.currentTimeMillis();
                    Navigator.toast(result.getMessage(), "error");
                    break;
                default:
                    Navigator.toast(result.getMessage(), "info");
                    break;
            }
            header.refresh();
        } catch (GameException e) {
            Dialogs.gameError(e);
        }
    }

    private void clearSelection() {
        selection.clear();
        updateLabels();
        canvas.repaint();
    }

    private void updateLabels() {
        int found = session.getState().getFoundConnections().size();
        int total = session.getCrimeCase().getConnections().size();
        countLabel.setText("Connections found: " + found + " / " + total);
        selectionLabel.setText(Ui.html(selection.isEmpty() ? "Select the first item to connect."
                : "Selected: " + session.getCrimeCase().displayNameOf(selection.get(0))
                + ". Now select the item to link it with.", 260));
    }

    private void addNote(ClueConnection connection) {
        CrimeCase crimeCase = session.getCrimeCase();
        JPanel note = new JPanel(null) {
            @Override
            protected void paintComponent(Graphics g) {
                g.setColor(new Color(0xF3E3A0));
                g.fillRect(0, 0, getWidth(), getHeight());
                g.setColor(new Color(0, 0, 0, 40));
                g.fillRect(0, getHeight() - 3, getWidth(), 3);
            }
        };
        note.setLayout(new BoxLayout(note, BoxLayout.Y_AXIS));
        note.setBorder(BorderFactory.createEmptyBorder(10, 12, 10, 12));
        JLabel title = Ui.wrapped(crimeCase.displayNameOf(connection.getEndpointA()) + "  +  "
                + crimeCase.displayNameOf(connection.getEndpointB()), 250, Palette.serif(Font.BOLD, 13), new Color(0x4A3A12));
        JLabel text = Ui.wrapped(connection.getDeduction(), 250, Palette.sans(Font.PLAIN, 13), new Color(0x2B2410));
        title.setAlignmentX(LEFT_ALIGNMENT);
        text.setAlignmentX(LEFT_ALIGNMENT);
        note.add(title);
        note.add(Box.createVerticalStrut(5));
        note.add(text);
        note.setAlignmentX(LEFT_ALIGNMENT);
        notesBox.add(note, 0);
        notesBox.add(Box.createVerticalStrut(10), 1);
        notesBox.revalidate();
        notesBox.repaint();
        updateLabels();
    }

    // ------------------------------------------------------------------ the board drawing

    private final class BoardCanvas extends LogicalCanvas {
        private final BufferedImage cork = ResourceLoader.image("/images/backgrounds/corkboard.jpg");
        private final Timer animation = new Timer(30, e -> tick());
        private PinnedCard dragging;
        private double grabX;
        private double grabY;
        private boolean moved;

        private BoardCanvas() {
            MouseAdapter mouse = new MouseAdapter() {
                @Override
                public void mousePressed(MouseEvent e) {
                    Point2D p = toLogical(e.getPoint());
                    dragging = cardAt(p);
                    moved = false;
                    if (dragging != null) {
                        grabX = p.getX() - dragging.x;
                        grabY = p.getY() - dragging.y;
                        cards.remove(dragging);
                        cards.add(dragging);            // bring to front
                        repaint();
                    }
                }

                @Override
                public void mouseDragged(MouseEvent e) {
                    if (dragging == null) {
                        return;
                    }
                    Point2D p = toLogical(e.getPoint());
                    double nx = p.getX() - grabX;
                    double ny = p.getY() - grabY;
                    if (Math.abs(nx - dragging.x) + Math.abs(ny - dragging.y) > 2) {
                        moved = true;
                    }
                    dragging.x = Math.max(0, Math.min(LOGICAL_WIDTH - dragging.width(), nx));
                    dragging.y = Math.max(0, Math.min(LOGICAL_HEIGHT - dragging.height(), ny));
                    repaint();
                }

                @Override
                public void mouseReleased(MouseEvent e) {
                    if (dragging != null && !moved && dragging.interactive) {
                        toggleSelection(dragging.id);
                    }
                    dragging = null;
                }

                @Override
                public void mouseMoved(MouseEvent e) {
                    PinnedCard over = cardAt(toLogical(e.getPoint()));
                    setCursor(Cursor.getPredefinedCursor(over != null && over.interactive
                            ? Cursor.HAND_CURSOR : Cursor.DEFAULT_CURSOR));
                }
            };
            addMouseListener(mouse);
            addMouseMotionListener(mouse);
        }

        @Override
        public void addNotify() {
            super.addNotify();
            animation.start();
        }

        @Override
        public void removeNotify() {
            animation.stop();
            super.removeNotify();
        }

        void stopAnimation() {
            animation.stop();
        }

        private void tick() {
            long now = System.currentTimeMillis();
            links.removeIf(l -> !l.correct && now - l.created > 1800);
            boolean active = !links.isEmpty() && links.stream().anyMatch(l -> l.animated && now - l.created < 2000);
            boolean shaking = cards.stream().anyMatch(c -> c.shakeStart > 0 && now - c.shakeStart < 450);
            if (active || shaking || !selection.isEmpty()) {
                repaint();
            }
        }

        private PinnedCard cardAt(Point2D p) {
            for (int i = cards.size() - 1; i >= 0; i--) {
                PinnedCard c = cards.get(i);
                if (p.getX() >= c.x && p.getX() <= c.x + c.width() && p.getY() >= c.y && p.getY() <= c.y + c.height()) {
                    return c;
                }
            }
            return null;
        }

        private double shakeOffset(PinnedCard card, long now) {
            if (card.shakeStart < 0 || now - card.shakeStart > 450) {
                return 0;
            }
            double t = (now - card.shakeStart) / 450.0;
            return Math.sin(t * Math.PI * 6) * 9 * (1 - t);
        }

        @Override
        protected void paintLogical(Graphics2D g) {
            g.drawImage(cork, 0, 0, LOGICAL_WIDTH, LOGICAL_HEIGHT, null);
            long now = System.currentTimeMillis();
            for (PinnedCard card : cards) {
                paintCard(g, card, now);
            }
            for (Link link : links) {
                paintLink(g, link, now);
            }
        }

        private void paintCard(Graphics2D g, PinnedCard card, long now) {
            Graphics2D g2 = (Graphics2D) g.create();
            double w = card.width();
            double h = card.height();
            double x = card.x + shakeOffset(card, now);
            g2.rotate(Math.toRadians(card.rotation), x + w / 2, card.y + h / 2);
            if (card.picture == null) {
                g2.setComposite(java.awt.AlphaComposite.getInstance(java.awt.AlphaComposite.SRC_OVER, 0.72f));
            }
            // shadow + paper
            g2.setColor(new Color(0, 0, 0, 90));
            g2.fill(new RoundRectangle2D.Double(x + 5, card.y + 7, w, h, 4, 4));
            g2.setColor(card.id.startsWith("missing") ? new Color(0xC9C0AB) : new Color(0xF1E9D6));
            g2.fill(new RoundRectangle2D.Double(x, card.y, w, h, 4, 4));
            // picture
            if (card.picture != null) {
                g2.drawImage(card.picture, (int) x + 10, (int) card.y + 10, null);
            } else {
                g2.setColor(new Color(0, 0, 0, 90));
                g2.fillRect((int) x + 10, (int) card.y + 10, card.pictureWidth, card.pictureHeight);
                g2.setColor(new Color(0xE6EBF0));
                g2.setFont(Palette.serif(Font.BOLD, 54));
                FontMetrics big = g2.getFontMetrics();
                g2.drawString("?", (float) (x + 10 + (card.pictureWidth - big.stringWidth("?")) / 2.0),
                        (float) (card.y + 10 + card.pictureHeight / 2.0 + big.getAscent() / 2.5));
            }
            // caption (up to two lines)
            g2.setColor(new Color(0x2A2418));
            g2.setFont(Palette.serif(Font.BOLD, 13));
            FontMetrics fm = g2.getFontMetrics();
            List<String> lines = wrap(card.caption, fm, card.pictureWidth);
            double textY = card.y + 10 + card.pictureHeight + 8 + fm.getAscent();
            for (int i = 0; i < Math.min(2, lines.size()); i++) {
                String line = lines.get(i);
                g2.drawString(line, (float) (x + (w - fm.stringWidth(line)) / 2.0), (float) (textY + i * (fm.getHeight() - 1)));
            }
            // selection highlight
            if (selection.contains(card.id)) {
                g2.setColor(Palette.gold);
                g2.setStroke(new BasicStroke(5f));
                g2.draw(new RoundRectangle2D.Double(x - 4, card.y - 4, w + 8, h + 8, 8, 8));
            }
            // pin
            g2.setColor(new Color(0, 0, 0, 120));
            g2.fill(new Ellipse2D.Double(x + w / 2 - 6, card.y + 1, 18, 18));
            g2.setColor(new Color(0xB8323C));
            g2.fill(new Ellipse2D.Double(x + w / 2 - 8, card.y - 2, 16, 16));
            g2.setColor(new Color(0x5A1018));
            g2.setStroke(new BasicStroke(1.2f));
            g2.draw(new Ellipse2D.Double(x + w / 2 - 8, card.y - 2, 16, 16));
            g2.setColor(new Color(255, 255, 255, 110));
            g2.fill(new Ellipse2D.Double(x + w / 2 - 4, card.y + 1, 5, 5));
            g2.dispose();
        }

        private List<String> wrap(String text, FontMetrics fm, int width) {
            List<String> lines = new ArrayList<>();
            StringBuilder line = new StringBuilder();
            for (String word : text.split(" ")) {
                String test = line.length() == 0 ? word : line + " " + word;
                if (fm.stringWidth(test) > width && line.length() > 0) {
                    lines.add(line.toString());
                    line = new StringBuilder(word);
                } else {
                    line = new StringBuilder(test);
                }
            }
            if (line.length() > 0) {
                lines.add(line.toString());
            }
            return lines;
        }

        private void paintLink(Graphics2D g, Link link, long now) {
            PinnedCard a = byId.get(link.a);
            PinnedCard b = byId.get(link.b);
            if (a == null || b == null) {
                return;
            }
            double ax = a.x + a.width() / 2.0 + shakeOffset(a, now);
            double ay = a.y + 10;
            double bx = b.x + b.width() / 2.0 + shakeOffset(b, now);
            double by = b.y + 10;
            double sag = Math.min(160, Math.hypot(bx - ax, by - ay) * 0.18);
            QuadCurve2D curve = new QuadCurve2D.Double(ax, ay, (ax + bx) / 2, (ay + by) / 2 + sag, bx, by);

            Graphics2D g2 = (Graphics2D) g.create();
            float alpha = 1f;
            BasicStroke stroke;
            Color colour;
            if (link.correct) {
                colour = Palette.STRING_RED;
                double progress = 1.0;
                if (link.animated) {
                    progress = Math.min(1.0, (now - link.created) / 650.0);
                }
                if (progress < 1.0) {
                    double length = length(curve);
                    stroke = new BasicStroke(4f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND, 10f,
                            new float[]{(float) (length * progress), (float) (length * 2)}, 0f);
                } else {
                    stroke = new BasicStroke(4f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND);
                }
            } else {
                colour = Palette.MUTED;
                stroke = new BasicStroke(4f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND, 10f, new float[]{12f, 10f}, 0f);
                long age = now - link.created;
                alpha = age < 400 ? 1f : (float) Math.max(0, 1 - (age - 400) / 1400.0);
            }
            g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
            g2.setComposite(java.awt.AlphaComposite.getInstance(java.awt.AlphaComposite.SRC_OVER, alpha));
            g2.translate(2, 3);
            g2.setColor(new Color(0, 0, 0, 110));
            g2.setStroke(stroke);
            g2.draw(curve);
            g2.translate(-2, -3);
            g2.setColor(colour);
            g2.draw(curve);
            g2.dispose();
        }

        private double length(QuadCurve2D curve) {
            PathIterator it = curve.getPathIterator(null, 0.5);
            double[] c = new double[6];
            double total = 0;
            double lx = 0;
            double ly = 0;
            boolean first = true;
            while (!it.isDone()) {
                int type = it.currentSegment(c);
                if (!first && type == PathIterator.SEG_LINETO) {
                    total += Math.hypot(c[0] - lx, c[1] - ly);
                }
                lx = c[0];
                ly = c[1];
                first = false;
                it.next();
            }
            return total;
        }
    }
}

// ======================================================================
// ui/EvidenceDetailPanel.java
// ======================================================================
/**
 * EvidenceDetailPanel - the evidence file that opens over the crime scene: picture, description,
 * location, possible connections and notes, with the buttons "Add to Inventory" and
 * "Analyse Evidence". The analysis text is produced by the polymorphic
 * {@code Evidence.analyze()} method of the evidence subclass.
 */
final class EvidenceDetailPanel extends Card {

    private static final int TEXT_WIDTH = 470;

    private final Evidence evidence;
    private final InvestigationService session;
    private final Runnable onChange;
    private final JLabel statusBadge = Ui.badge("COLLECTED", Palette.alpha(Palette.GREEN, 70), new java.awt.Color(0x9ED6A6));
    private final JLabel analysisText = Ui.wrapped("", TEXT_WIDTH - 20, Palette.sans(Font.PLAIN, 14), Palette.TEXT);
    private final Card analysisBox = new Card(new BorderLayout(0, 6)).withPadding(10, 14, 10, 14)
            .withFill(Palette.alpha(Palette.blue, 30)).withOutline(Palette.alpha(Palette.blue, 160));
    private final GameButton addButton = new GameButton("Add to Inventory", GameButton.Style.PRIMARY);
    private final GameButton analyzeButton = new GameButton("Analyse Evidence");
    private JComponent overlay;
    private Timer typing;

    private EvidenceDetailPanel(Evidence evidence, InvestigationService session, Runnable onChange) {
        super(new BorderLayout(24, 0));
        this.evidence = evidence;
        this.session = session;
        this.onChange = onChange;
        withFill(Palette.NAVY).withOutline(Palette.goldWarm).withPadding(24, 26, 20, 26);

        // left: picture + badges
        JPanel badges = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 8, 0));
        badges.add(Ui.badge("ID  " + evidence.getId(), Palette.alpha(Palette.gold, 40), Palette.gold));
        badges.add(Ui.badge(evidence.getType().getLabel().toUpperCase(), Palette.alpha(Palette.blue, 50), Palette.TEXT));
        badges.add(statusBadge);
        JPanel left = Ui.column(10, new ImageFrame(evidence.getImagePath(), 430, 322, 5, true, false), badges);
        add(left, BorderLayout.WEST);

        // right: details
        JPanel details = Ui.column(8,
                Ui.kicker("Evidence " + evidence.getId() + "  |  " + evidence.getSceneObject()),
                Ui.wrapped(evidence.getName().toUpperCase(), TEXT_WIDTH, Palette.serif(Font.BOLD, 26), Palette.gold),
                Ui.body(evidence.getDescription(), TEXT_WIDTH),
                Ui.kicker("Found at"),
                Ui.body(evidence.getLocation(), TEXT_WIDTH),
                Ui.kicker("Possible connections"));
        for (String connection : evidence.getPossibleConnections()) {
            JLabel line = Ui.body("•  " + connection, TEXT_WIDTH);
            line.setAlignmentX(LEFT_ALIGNMENT);
            details.add(line);
        }
        details.add(javax.swing.Box.createVerticalStrut(6));
        JComponent notesTitle = Ui.kicker("Detective notes");
        notesTitle.setAlignmentX(LEFT_ALIGNMENT);
        details.add(notesTitle);
        JLabel notes = Ui.wrapped(evidence.getNotes(), TEXT_WIDTH, Palette.sans(Font.ITALIC, 14), Palette.MUTED);
        notes.setAlignmentX(LEFT_ALIGNMENT);
        details.add(notes);
        details.add(javax.swing.Box.createVerticalStrut(10));
        analysisBox.add(Ui.kicker("Lab analysis"), BorderLayout.NORTH);
        analysisBox.add(analysisText, BorderLayout.CENTER);
        analysisBox.setAlignmentX(LEFT_ALIGNMENT);
        analysisBox.setMaximumSize(new Dimension(TEXT_WIDTH + 20, 400));
        details.add(analysisBox);

        JPanel holder = Ui.transparent(new BorderLayout());
        holder.add(details, BorderLayout.NORTH);
        JScrollPane scroll = new JScrollPane(holder, ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        scroll.setOpaque(false);
        scroll.getViewport().setOpaque(false);
        scroll.setBorder(null);
        scroll.getVerticalScrollBar().setUnitIncrement(16);
        scroll.setPreferredSize(new Dimension(TEXT_WIDTH + 30, 340));
        add(scroll, BorderLayout.CENTER);

        // bottom: buttons
        addButton.addActionListener(e -> onAdd());
        analyzeButton.addActionListener(e -> onAnalyze());
        GameButton close = new GameButton("Close");
        close.addActionListener(e -> close());
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        buttons.setBorder(BorderFactory.createEmptyBorder(14, 0, 0, 0));
        buttons.add(addButton);
        buttons.add(analyzeButton);
        buttons.add(close);
        add(buttons, BorderLayout.SOUTH);

        getInputMap(WHEN_IN_FOCUSED_WINDOW).put(KeyStroke.getKeyStroke(KeyEvent.VK_ESCAPE, 0), "close");
        getActionMap().put("close", new javax.swing.AbstractAction() {
            @Override
            public void actionPerformed(java.awt.event.ActionEvent e) {
                close();
            }
        });
        updateState(false);
    }

    /** Opens the evidence file over the current screen. */
    public static void show(Evidence evidence, InvestigationService session, Runnable onChange) {
        try {
            EvidenceDetailPanel panel = new EvidenceDetailPanel(evidence, session, onChange);
            panel.overlay = Navigator.showOverlay(panel);
        } catch (RuntimeException e) {
            Dialogs.unexpected("The evidence file could not be opened", e);
        }
    }

    private void close() {
        if (typing != null) {
            typing.stop();
        }
        Navigator.closeOverlay(overlay);
    }

    private void updateState(boolean animateAnalysis) {
        boolean collected = session.getState().isCollected(evidence.getId());
        boolean analysed = session.getState().isAnalyzed(evidence.getId());
        addButton.setEnabled(!collected);
        addButton.setText(collected ? "✔  In Inventory" : "Add to Inventory");
        statusBadge.setVisible(collected);
        statusBadge.setText(analysed ? "ANALYSED" : "COLLECTED");
        analyzeButton.setText(analysed ? "View Analysis" : "Analyse Evidence");
        analysisBox.setVisible(analysed);
        if (analysed) {
            String report = evidence.analyze();    // polymorphic call through the Evidence reference
            if (animateAnalysis) {
                typing = Ui.typewriter(text -> Ui.setWrapped(analysisText, text, TEXT_WIDTH - 20), report, 3, null);
            } else {
                Ui.setWrapped(analysisText, report, TEXT_WIDTH - 20);
            }
        }
        revalidate();
        repaint();
    }

    private void onAdd() {
        try {
            session.collect(evidence.getId());
            AudioManager.get().play(AudioManager.Sfx.COLLECT);
            Navigator.toast(evidence.getName() + " added to your inventory.", "success");
            updateState(false);
            onChange.run();
        } catch (GameException e) {
            Dialogs.gameError(e);
        }
    }

    private void onAnalyze() {
        boolean firstTime = !session.getState().isAnalyzed(evidence.getId());
        try {
            session.analyze(evidence.getId());
            if (firstTime) {
                AudioManager.get().play(AudioManager.Sfx.ANALYZE);
            }
            updateState(firstTime);
            onChange.run();
        } catch (GameException e) {
            Dialogs.gameError(e);
        }
    }
}

// ======================================================================
// ui/GameButton.java
// ======================================================================
/**
 * GameButton - a custom-painted button in the noir style of the game.
 *
 * <p>It is a subclass of {@link JButton} that changes only the way the button is drawn
 * (inheritance + polymorphism: Swing calls {@link #paintComponent} on whatever button it
 * holds). It also plays the hover and click sound by itself.</p>
 */
class GameButton extends JButton {

    /** The visual variants of the button. */
    public enum Style { NORMAL, PRIMARY, MENU, TAB, QUESTION, CONFRONT, CHIP }

    private final Style style;
    private boolean active;      // used by the TAB style (current tab) and CHIP style (selected)
    private boolean hover;
    private float amount;            // 0..1 animated hover amount
    private long shineStart = -10_000;
    private long entranceAt = -1;
    private final int staggerIndex;
    private static int staggerCounter;
    private final Timer animator = new Timer(16, null);

    /** Called when a new screen is built so its menu buttons slide in one after the other. */
    static void resetStagger() {
        staggerCounter = 0;
    }

    public GameButton(String text) {
        this(text, Style.NORMAL);
    }

    public GameButton(String text, Style style) {
        super(text);
        this.style = style;
        this.staggerIndex = style == Style.MENU ? staggerCounter++ : -1;
        animator.addActionListener(e -> animate());
        setContentAreaFilled(false);
        setBorderPainted(false);
        setFocusPainted(false);
        setOpaque(false);
        setRolloverEnabled(true);
        setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        setFont(fontFor(style));
        setMargin(new Insets(0, 0, 0, 0));
        switch (style) {
            case MENU:
                setHorizontalAlignment(SwingConstants.LEFT);
                setBorder(javax.swing.BorderFactory.createEmptyBorder(14, 24, 14, 24));
                break;
            case QUESTION:
            case CONFRONT:
                setHorizontalAlignment(SwingConstants.LEFT);
                setBorder(javax.swing.BorderFactory.createEmptyBorder(9, 18, 9, 18));
                break;
            case TAB:
                setBorder(javax.swing.BorderFactory.createEmptyBorder(9, 14, 9, 14));
                break;
            case PRIMARY:
                setBorder(javax.swing.BorderFactory.createEmptyBorder(11, 26, 11, 26));
                break;
            case CHIP:
                setHorizontalAlignment(SwingConstants.CENTER);
                setVerticalTextPosition(SwingConstants.BOTTOM);
                setHorizontalTextPosition(SwingConstants.CENTER);
                setBorder(javax.swing.BorderFactory.createEmptyBorder(8, 8, 8, 8));
                break;
            default:
                setBorder(javax.swing.BorderFactory.createEmptyBorder(7, 16, 7, 16));
                break;
        }
        // The text colour must stay readable when the button is disabled, so the UI paints
        // the text itself in the colour chosen by updateColours().
        setUI(new BasicButtonUI() {
            @Override
            protected void paintText(Graphics g, AbstractButton b, Rectangle textRect, String text) {
                View view = (View) b.getClientProperty(javax.swing.plaf.basic.BasicHTML.propertyKey);
                if (view != null) {
                    view.paint(g, textRect);
                    return;
                }
                FontMetrics fm = g.getFontMetrics();
                g.setColor(b.getForeground());
                g.drawString(text, textRect.x, textRect.y + fm.getAscent());
            }
        });
        updateColours();
        addMouseListener(new MouseAdapter() {
            @Override
            public void mouseEntered(MouseEvent e) {
                hover = true;
                if (isEnabled()) {
                    AudioManager.get().play(AudioManager.Sfx.HOVER);
                    shineStart = Fx.millis();
                }
                updateColours();
                animator.start();
                repaint();
            }

            @Override
            public void mouseExited(MouseEvent e) {
                hover = false;
                updateColours();
                animator.start();
                repaint();
            }

            @Override
            public void mousePressed(MouseEvent e) {
                if (isEnabled()) {
                    AudioManager.get().play(AudioManager.Sfx.CLICK);
                }
            }
        });
    }

    @Override
    public void addNotify() {
        super.addNotify();
        if (staggerIndex >= 0) {
            entranceAt = Fx.millis() + 120L + staggerIndex * 90L;
            animator.start();
        }
    }

    @Override
    public void removeNotify() {
        animator.stop();
        super.removeNotify();
    }

    private void animate() {
        float target = hover && isEnabled() ? 1f : 0f;
        amount += (target - amount) * 0.28f;
        if (Math.abs(target - amount) < 0.01f) {
            amount = target;
        }
        boolean busy = amount != target || Fx.millis() - shineStart < 700
                || (entranceAt > 0 && Fx.millis() - entranceAt < 600);
        if (!busy) {
            animator.stop();
        }
        repaint();
    }

    @Override
    public void paint(Graphics g0) {
        if (entranceAt <= 0) {
            super.paint(g0);
            return;
        }
        double p = Fx.easeOut((Fx.millis() - entranceAt) / 480.0);
        if (p >= 1) {
            super.paint(g0);
            return;
        }
        Graphics2D g = (Graphics2D) g0.create();
        g.translate(-40 * (1 - p), 0);
        g.setComposite(java.awt.AlphaComposite.SrcOver.derive((float) Math.max(0, p)));
        super.paint(g);
        g.dispose();
    }

    private static java.awt.Font fontFor(Style style) {
        switch (style) {
            case MENU:
                return Palette.serif(java.awt.Font.BOLD, 16);
            case TAB:
                return Palette.serif(java.awt.Font.BOLD, 15);
            case QUESTION:
            case CONFRONT:
                return Palette.sans(java.awt.Font.PLAIN, 14);
            case PRIMARY:
                return Palette.sans(java.awt.Font.BOLD, 15);
            case CHIP:
                return Palette.sans(java.awt.Font.PLAIN, 12);
            default:
                return Palette.sans(java.awt.Font.BOLD, 13);
        }
    }

    /** Marks the button as the current tab / selected chip. */
    public void setActive(boolean active) {
        this.active = active;
        updateColours();
        repaint();
    }

    public boolean isActive() {
        return active;
    }

    @Override
    public void setEnabled(boolean enabled) {
        super.setEnabled(enabled);
        updateColours();
        setCursor(Cursor.getPredefinedCursor(enabled ? Cursor.HAND_CURSOR : Cursor.DEFAULT_CURSOR));
    }

    @Override
    public void setText(String text) {
        super.setText(text);
        if (style != null) {
            updateColours();
        }
    }

    private void updateColours() {
        if (style == null) {
            return;
        }
        java.awt.Color color;
        if (!isEnabled()) {
            color = style == Style.PRIMARY ? Palette.alpha(Palette.BLACK, 150) : Palette.alpha(Palette.MUTED, 150);
        } else {
            switch (style) {
                case PRIMARY:
                    color = Palette.BLACK;
                    break;
                case MENU:
                    color = hover ? Palette.TEXT : Palette.gold;
                    break;
                case TAB:
                    color = active || hover ? Palette.gold : Palette.MUTED;
                    break;
                case CONFRONT:
                    color = new java.awt.Color(0xF2C2C6);
                    break;
                default:
                    color = Palette.TEXT;
                    break;
            }
        }
        setForeground(color);
    }

    @Override
    public Dimension getPreferredSize() {
        Dimension size = super.getPreferredSize();
        if (style == Style.MENU) {
            return new Dimension(Math.max(size.width, 330), size.height);
        }
        return size;
    }

    @Override
    protected void paintComponent(Graphics g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);
        int w = getWidth();
        int h = getHeight();
        boolean enabled = isEnabled();
        boolean pressed = getModel().isPressed();
        RoundRectangle2D shape = new RoundRectangle2D.Float(0.5f, 0.5f, w - 1f, h - 1f, 8, 8);

        switch (style) {
            case PRIMARY: {
                java.awt.Color top = Fx.lerp(Palette.gold, Palette.gold.brighter(), enabled ? amount : 0);
                java.awt.Color bottom = Palette.goldWarm;
                if (!enabled) {
                    top = Palette.alpha(top, 90);
                    bottom = Palette.alpha(bottom, 90);
                }
                g.setPaint(new GradientPaint(0, 0, top, 0, h, bottom));
                g.fill(shape);
                g.setColor(Palette.alpha(Palette.goldWarm, enabled ? 255 : 90));
                g.setStroke(new BasicStroke(1f));
                g.draw(shape);
                if (enabled) {
                    // soft inner glow while hovered
                    g.setColor(new java.awt.Color(255, 244, 214, (int) (70 * amount)));
                    g.setStroke(new BasicStroke(3f));
                    g.draw(new RoundRectangle2D.Float(2f, 2f, w - 4f, h - 4f, 7, 7));
                    // a light streak sweeps across once per hover
                    double sp = (Fx.millis() - shineStart) / 650.0;
                    if (sp >= 0 && sp <= 1) {
                        java.awt.Shape oldClip = g.getClip();
                        g.clip(shape);
                        double cx = -40 + (w + 80) * Fx.easeOut(sp);
                        g.setPaint(new GradientPaint((float) cx - 26, 0, new java.awt.Color(255, 255, 255, 0),
                                (float) cx, 0, new java.awt.Color(255, 255, 255, 120)));
                        g.fill(new java.awt.geom.Rectangle2D.Double(cx - 26, 0, 26, h));
                        g.setPaint(new GradientPaint((float) cx, 0, new java.awt.Color(255, 255, 255, 120),
                                (float) cx + 26, 0, new java.awt.Color(255, 255, 255, 0)));
                        g.fill(new java.awt.geom.Rectangle2D.Double(cx, 0, 26, h));
                        g.setClip(oldClip);
                    }
                }
                break;
            }
            case TAB: {
                if (active) {
                    g.setColor(Palette.alpha(Palette.gold, 40));
                    g.fill(shape);
                    g.setColor(Palette.gold);
                    g.setStroke(new BasicStroke(2f));
                    g.drawLine(8, h - 3, w - 8, h - 3);
                } else if (amount > 0.01f) {
                    g.setColor(Palette.alpha(Palette.gold, (int) (150 * amount)));
                    g.setStroke(new BasicStroke(2f));
                    int half = (int) ((w - 16) / 2 * amount);
                    g.drawLine(w / 2 - half, h - 3, w / 2 + half, h - 3);
                }
                break;
            }
            case CONFRONT: {
                g.setColor(new java.awt.Color(168, 59, 69, (int) (55 + 45 * amount)));
                g.fill(shape);
                g.setColor(new java.awt.Color(168, 59, 69, enabled ? 200 : 110));
                g.draw(shape);
                break;
            }
            case QUESTION: {
                g.setColor(Palette.alpha(Palette.blue, (int) (32 + 40 * amount)));
                g.fill(shape);
                g.setColor(Palette.alpha(Palette.blue, enabled ? 170 : 80));
                g.draw(shape);
                break;
            }
            case CHIP: {
                g.setColor(active ? Palette.alpha(Palette.gold, 46) : new java.awt.Color(5, 8, 12, 150));
                g.fill(shape);
                g.setColor(active ? Palette.gold : Palette.alpha(Palette.MUTED, 110));
                g.setStroke(new BasicStroke(active ? 2f : 1f));
                g.draw(shape);
                break;
            }
            case MENU: {
                g.setColor(Palette.alpha(Palette.NAVY, 235));
                g.fill(shape);
                if (enabled && amount > 0.01f) {
                    g.setPaint(new GradientPaint(0, 0, Palette.alpha(Palette.gold, (int) (95 * amount)),
                            w, 0, Palette.alpha(Palette.gold, (int) (12 * amount))));
                    g.fill(shape);
                    // gold accent bar grows from the middle of the left edge
                    int bar = (int) ((h - 10) * amount);
                    g.setColor(Palette.gold);
                    g.fill(new RoundRectangle2D.Float(0, (h - bar) / 2f, 4f, bar, 3, 3));
                    // arrow slides in on the right
                    g.setColor(Palette.alpha(Palette.gold, (int) (255 * amount)));
                    g.setStroke(new BasicStroke(2.2f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
                    int ax = w - 30 + (int) (8 * amount);
                    g.drawLine(ax, h / 2 - 6, ax + 6, h / 2);
                    g.drawLine(ax + 6, h / 2, ax, h / 2 + 6);
                    g.setStroke(new BasicStroke(1f));
                }
                g.setColor(Palette.alpha(Palette.goldWarm, enabled ? (int) (150 + 105 * amount) : 60));
                g.draw(shape);
                break;
            }
            default: {
                g.setColor(enabled ? Fx.lerp(Palette.alpha(Palette.NAVY, 235), Palette.CHARCOAL, amount)
                        : Palette.alpha(Palette.NAVY, 235));
                g.fill(shape);
                g.setColor(Palette.alpha(Palette.goldWarm, enabled ? (int) (160 + 95 * amount) : 70));
                g.draw(shape);
                break;
            }
        }
        if (pressed && enabled) {
            g.setColor(new java.awt.Color(0, 0, 0, 50));
            g.fill(shape);
        }
        g.dispose();
        Graphics2D tg = (Graphics2D) g0.create();
        if (style == Style.MENU) {
            tg.translate(8 * amount, 0);      // the label nudges forward on hover
        }
        super.paintComponent(tg);
        tg.dispose();
    }
}

// ======================================================================
// ui/GradientTitle.java
// ======================================================================
/**
 * GradientTitle - big serif title painted with a gold gradient and a soft shadow
 * (the "DETECTIVE" logo text).
 */
class GradientTitle extends JComponent {

    private final String text;
    private final Font font;
    private final Timer timer = new Timer(40, e -> repaint());
    private long born;

    public GradientTitle(String text, float size) {
        this.text = text;
        this.font = Palette.serif(Font.BOLD, size);
        setOpaque(false);
    }

    @Override
    public void addNotify() {
        super.addNotify();
        born = Fx.millis();
        timer.start();
    }

    @Override
    public void removeNotify() {
        timer.stop();
        super.removeNotify();
    }

    @Override
    public Dimension getPreferredSize() {
        FontMetrics fm = getFontMetrics(font);
        return new Dimension(fm.stringWidth(text) + 16, fm.getHeight() + 8);
    }

    @Override
    protected void paintComponent(Graphics g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);
        g.setFont(font);
        FontMetrics fm = g.getFontMetrics();
        int x = (getWidth() - fm.stringWidth(text)) / 2;
        int y = (getHeight() - fm.getHeight()) / 2 + fm.getAscent();

        // entrance: fade in and settle from slightly larger
        double in = born == 0 ? 1.0 : Fx.easeOut((Fx.millis() - born) / 900.0);
        g.setComposite(java.awt.AlphaComposite.SrcOver.derive((float) Math.max(0.0, Math.min(1.0, in))));
        double zoom = 1.0 + 0.10 * (1 - in);
        g.translate(getWidth() / 2.0, getHeight() / 2.0);
        g.scale(zoom, zoom);
        g.translate(-getWidth() / 2.0, -getHeight() / 2.0);

        Shape outline = font.createGlyphVector(g.getFontRenderContext(), text).getOutline(x, y);
        double t = Fx.seconds();

        // breathing golden glow behind the letters
        double breathe = 0.5 + 0.5 * Math.sin(t * 1.5);
        g.setStroke(new BasicStroke(14f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        g.setColor(Palette.alpha(Palette.gold, (int) (10 + 12 * breathe)));
        g.draw(outline);
        g.setStroke(new BasicStroke(7f, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
        g.setColor(Palette.alpha(Palette.gold, (int) (18 + 22 * breathe)));
        g.draw(outline);

        g.setColor(new java.awt.Color(0, 0, 0, 150));
        g.drawString(text, x + 3, y + 4);
        g.setPaint(new GradientPaint(0, y - fm.getAscent(), Palette.gold.brighter(),
                0, y + fm.getDescent(), Palette.goldWarm.darker()));
        g.drawString(text, x, y);

        // a bright glint sweeps across the letters every few seconds
        double cycle = (t % 5.5) / 1.2;
        if (cycle >= 0 && cycle <= 1) {
            double cx = -60 + (getWidth() + 120) * cycle;
            Shape oldClip = g.getClip();
            g.clip(outline);
            g.setPaint(new java.awt.LinearGradientPaint((float) cx - 50, 0, (float) cx + 50, 0,
                    new float[]{0f, 0.5f, 1f}, new java.awt.Color[]{new java.awt.Color(255, 255, 255, 0),
                    new java.awt.Color(255, 252, 235, 210), new java.awt.Color(255, 255, 255, 0)}));
            g.fillRect((int) cx - 50, 0, 100, getHeight());
            g.setClip(oldClip);
        }
        g.dispose();
    }
}

// ======================================================================
// ui/ImageFrame.java
// ======================================================================
/**
 * ImageFrame - shows a picture scaled to <i>cover</i> a fixed size (centre-cropped, never
 * stretched) with rounded corners and a thin gold frame. Locked cases use the grey version.
 */
class ImageFrame extends JComponent {

    private final BufferedImage image;
    private final int width;
    private final int height;
    private final int radius;
    private final boolean border;
    private String stamp;
    private Color stampColour = Palette.RED;
    private double stampAngle;
    private float stampSize = 24;
    private BufferedImage big;
    private float zoom;
    private boolean hovering;
    private final Timer zoomTimer = new Timer(16, null);

    /** The picture slowly zooms in while the mouse is over it. */
    public ImageFrame withHoverZoom() {
        BufferedImage source = ResourceLoader.image(zoomPath);
        this.big = Ui.cover(source, (int) (width * 1.16), (int) (height * 1.16));
        if (greyZoom) {
            this.big = Ui.greyscale(this.big);
        }
        zoomTimer.addActionListener(e -> {
            float target = hovering ? 1f : 0f;
            zoom += (target - zoom) * 0.14f;
            if (Math.abs(target - zoom) < 0.005f) {
                zoom = target;
                zoomTimer.stop();
            }
            repaint();
        });
        addMouseListener(new MouseAdapter() {
            @Override
            public void mouseEntered(MouseEvent e) {
                hovering = true;
                zoomTimer.start();
            }

            @Override
            public void mouseExited(MouseEvent e) {
                hovering = false;
                zoomTimer.start();
            }
        });
        return this;
    }

    private String zoomPath;
    private boolean greyZoom;

    public ImageFrame(String path, int width, int height) {
        this(path, width, height, 4, true, false);
    }

    public ImageFrame(String path, int width, int height, int radius, boolean border, boolean greyscale) {
        this.width = width;
        this.height = height;
        this.radius = radius;
        this.border = border;
        this.zoomPath = path;
        this.greyZoom = greyscale;
        BufferedImage cropped = Ui.cover(ResourceLoader.image(path), width, height);
        this.image = greyscale ? Ui.greyscale(cropped) : cropped;
        setPreferredSize(new Dimension(width, height));
        setMinimumSize(new Dimension(width, height));
        setMaximumSize(new Dimension(width, height));
        setOpaque(false);
    }

    @Override
    protected void paintComponent(Graphics g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        Shape clip = new RoundRectangle2D.Float(0, 0, width, height, radius * 2f, radius * 2f);
        Shape oldClip = g.getClip();
        g.clip(clip);                 // narrows the clip (keeps scroll panes working)
        if (big != null && zoom > 0.001f) {
            g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);
            double dw = width * (1.0 + 0.12 * zoom);
            double dh = height * (1.0 + 0.12 * zoom);
            g.drawImage(big, (int) ((width - dw) / 2), (int) ((height - dh) / 2), (int) dw, (int) dh, null);
        } else {
            g.drawImage(image, 0, 0, null);
        }
        g.setClip(oldClip);
        if (stamp != null) {
            paintStamp(g);
        }
        if (border) {
            g.setColor(Palette.alpha(Palette.goldWarm, 200));
            g.setStroke(new BasicStroke(1.4f));
            g.draw(new RoundRectangle2D.Float(0.7f, 0.7f, width - 1.4f, height - 1.4f, radius * 2f, radius * 2f));
        }
        g.dispose();
    }

    /** Adds a rotated rubber-stamp text (e.g. LOCKED, CASE CLOSED) over the picture. */
    public ImageFrame withStamp(String text, Color color, double degrees, float fontSize) {
        this.stamp = text;
        this.stampColour = color;
        this.stampAngle = Math.toRadians(degrees);
        this.stampSize = fontSize;
        return this;
    }

    private void paintStamp(Graphics2D g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.rotate(stampAngle, width / 2.0, height / 2.0);
        java.awt.Font font = Palette.serif(java.awt.Font.BOLD, stampSize);
        g.setFont(font);
        java.awt.FontMetrics fm = g.getFontMetrics();
        int textWidth = fm.stringWidth(stamp);
        int boxW = textWidth + 36;
        int boxH = fm.getHeight() + 10;
        int x = (width - boxW) / 2;
        int y = (height - boxH) / 2;
        g.setColor(new Color(stampColour.getRed(), stampColour.getGreen(), stampColour.getBlue(), 40));
        g.fillRoundRect(x, y, boxW, boxH, 8, 8);
        g.setColor(stampColour);
        g.setStroke(new BasicStroke(3.5f));
        g.drawRoundRect(x, y, boxW, boxH, 8, 8);
        g.drawString(stamp, x + 18, y + 5 + fm.getAscent());
        g.dispose();
    }

    /** Convenience colour used behind transparent pictures. */
    public static Color backdrop() {
        return new Color(5, 8, 12, 180);
    }
}

// ======================================================================
// ui/InterrogationScreen.java
// ======================================================================
/**
 * InterrogationScreen - question the suspects. Each answer is shown in a chat history. Some
 * questions stay locked until the related evidence is found; "confrontation" questions
 * (presenting evidence) lower the suspect's composure.
 *
 * <p>Note the polymorphic call {@code character.interact()}: the suspect is used through its
 * parent type {@link GameCharacter}.</p>
 */
class InterrogationScreen extends JPanel implements ScreenController {

    private static final int BUBBLE_WIDTH = 400;

    private final InvestigationService session = GameContext.get().getSession().orElse(null);
    private final InvestigationHeader header = new InvestigationHeader(Screen.INTERROGATION);
    private final JPanel suspectList = Ui.transparent(null);
    private final JPanel portraitHolder = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 0, 0));
    private final JPanel infoBox = Ui.transparent(null);
    private final JLabel interviewTitle = Ui.title("", 18);
    private final JPanel chatBox = Ui.transparent(null);
    private final JScrollPane chatScroll;
    private final JPanel questionsBox = Ui.transparent(null);
    private final JLabel lockedLabel = Ui.wrapped("", 600, Palette.sans(Font.PLAIN, 12), Palette.MUTED);
    private final Ui.Meter composureBar = new Ui.Meter(280, 10).withColour(Palette.RED);
    private final JLabel composureLabel = Ui.label("", Palette.sans(Font.BOLD, 11), Palette.gold);
    private Suspect selected;
    private Timer typing;

    public InterrogationScreen() {
        super(new BorderLayout());
        setOpaque(true);
        setBackground(Palette.BLACK);
        chatScroll = new JScrollPane(wrapTop(chatBox), ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        if (session == null) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        add(header, BorderLayout.NORTH);

        suspectList.setLayout(new BoxLayout(suspectList, BoxLayout.Y_AXIS));
        infoBox.setLayout(new BoxLayout(infoBox, BoxLayout.Y_AXIS));
        chatBox.setLayout(new BoxLayout(chatBox, BoxLayout.Y_AXIS));
        questionsBox.setLayout(new BoxLayout(questionsBox, BoxLayout.Y_AXIS));

        // left: suspect list
        Card listCard = new Card(new BorderLayout(0, 8)).withPadding(14, 12, 12, 12);
        listCard.add(Ui.sectionHeader("Suspects"), BorderLayout.NORTH);
        listCard.add(suspectList, BorderLayout.CENTER);
        listCard.setPreferredSize(new Dimension(290, 100));

        // middle: profile
        Card profileCard = new Card(new BorderLayout(0, 10)).withPadding(14, 14, 14, 14);
        profileCard.add(portraitHolder, BorderLayout.NORTH);
        JScrollPane infoScroll = new JScrollPane(wrapTop(infoBox), ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        transparent(infoScroll);
        profileCard.add(infoScroll, BorderLayout.CENTER);
        profileCard.setPreferredSize(new Dimension(340, 100));

        // right: chat + questions
        transparent(chatScroll);
        chatScroll.getVerticalScrollBar().setUnitIncrement(16);
        JScrollPane questionScroll = new JScrollPane(wrapTop(questionsBox), ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        transparent(questionScroll);
        questionScroll.getVerticalScrollBar().setUnitIncrement(16);
        questionScroll.setPreferredSize(new Dimension(100, 200));
        JPanel questionPanel = Ui.transparent(new BorderLayout(0, 6));
        questionPanel.add(Ui.sectionHeader("Ask a question"), BorderLayout.NORTH);
        questionPanel.add(questionScroll, BorderLayout.CENTER);
        questionPanel.add(lockedLabel, BorderLayout.SOUTH);

        Card interview = new Card(new BorderLayout(0, 10)).withPadding(14, 16, 14, 16);
        JPanel interviewHead = Ui.transparent(new BorderLayout());
        interviewHead.add(interviewTitle, BorderLayout.NORTH);
        interview.add(interviewHead, BorderLayout.NORTH);
        interview.add(chatScroll, BorderLayout.CENTER);
        interview.add(questionPanel, BorderLayout.SOUTH);

        JPanel body = Ui.transparent(new BorderLayout(14, 0));
        body.setBorder(BorderFactory.createEmptyBorder(12, 14, 14, 14));
        JPanel leftPair = Ui.transparent(new BorderLayout(14, 0));
        leftPair.add(listCard, BorderLayout.WEST);
        leftPair.add(profileCard, BorderLayout.CENTER);
        body.add(leftPair, BorderLayout.WEST);
        body.add(interview, BorderLayout.CENTER);
        add(body, BorderLayout.CENTER);

        select(session.getCrimeCase().getSuspects().get(0));
    }

    private static JPanel wrapTop(JComponent component) {
        JPanel holder = Ui.transparent(new BorderLayout());
        holder.add(component, BorderLayout.NORTH);
        return holder;
    }

    private static void transparent(JScrollPane scroll) {
        scroll.setOpaque(false);
        scroll.getViewport().setOpaque(false);
        scroll.setBorder(null);
    }

    @Override
    public void onHide() {
        if (typing != null) {
            typing.stop();
        }
    }

    // ------------------------------------------------------------------ suspects

    private void buildSuspectList() {
        suspectList.removeAll();
        for (Suspect suspect : session.getCrimeCase().getSuspects()) {
            long asked = suspect.getDialogue().stream().filter(d -> session.getState().isAsked(d.getId())).count();
            JPanel text = Ui.column(2,
                    Ui.wrapped(suspect.getName(), 150, Palette.serif(Font.BOLD, 14), Palette.gold),
                    Ui.wrapped(suspect.getOccupation(), 150, Palette.sans(Font.PLAIN, 11), Palette.MUTED),
                    Ui.label(asked + "/" + suspect.getDialogue().size() + " QUESTIONS", Palette.sans(Font.BOLD, 10), Palette.gold));
            boolean isSelected = suspect.equals(selected);
            Card tile = new Card(new BorderLayout(10, 0)).withPadding(8, 8, 8, 8)
                    .withFill(isSelected ? Palette.alpha(Palette.gold, 40) : Palette.alpha(Palette.NAVY, 220))
                    .withOutline(isSelected ? Palette.gold : Palette.alpha(Palette.goldWarm, 70));
            tile.add(new ImageFrame(suspect.getPortraitPath(), 56, 70, 3, true, false), BorderLayout.WEST);
            tile.add(text, BorderLayout.CENTER);
            tile.setMaximumSize(new Dimension(Integer.MAX_VALUE, 100));
            tile.setAlignmentX(LEFT_ALIGNMENT);
            tile.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
            tile.addMouseListener(new MouseAdapter() {
                @Override
                public void mouseClicked(MouseEvent e) {
                    AudioManager.get().play(AudioManager.Sfx.CLICK);
                    select(suspect);
                }
            });
            suspectList.add(tile);
            suspectList.add(Box.createVerticalStrut(8));
        }
        suspectList.revalidate();
        suspectList.repaint();
    }

    private void select(Suspect suspect) {
        if (typing != null) {
            typing.stop();
        }
        selected = suspect;
        buildSuspectList();
        portraitHolder.removeAll();
        portraitHolder.add(new ImageFrame(suspect.getPortraitPath(), 300, 330, 5, true, false));

        infoBox.removeAll();
        for (JComponent c : new JComponent[]{
                Ui.wrapped(suspect.getName().toUpperCase(), 300, Palette.serif(Font.BOLD, 22), Palette.gold),
                Ui.kicker(suspect.getOccupation()),
                Ui.wrapped(suspect.getRelationship(), 300, Palette.sans(Font.PLAIN, 13), Palette.MUTED),
                Box.createVerticalStrut(6) instanceof JComponent ? spacer(6) : spacer(0),
                Ui.kicker("Statement"),
                Ui.wrapped("“" + suspect.getStatement() + "”", 300, Palette.sans(Font.ITALIC, 14), Palette.TEXT),
                spacer(8), composureLabel, composureBar}) {
            c.setAlignmentX(LEFT_ALIGNMENT);
            infoBox.add(c);
            infoBox.add(Box.createVerticalStrut(4));
        }
        infoBox.revalidate();
        infoBox.repaint();
        interviewTitle.setText("INTERVIEW  -  " + suspect.getName().toUpperCase());
        rebuildHistory();
        rebuildQuestions();
        updateComposure();
    }

    private static JComponent spacer(int height) {
        JPanel p = Ui.transparent(null);
        p.setPreferredSize(new Dimension(1, height));
        p.setMaximumSize(new Dimension(1, height));
        return p;
    }

    // ------------------------------------------------------------------ conversation

    private void rebuildHistory() {
        chatBox.removeAll();
        GameCharacter character = selected;                 // parent-class reference
        addBubble(selected.getName(), character.interact(), false, false);   // polymorphic call
        InvestigationState state = session.getState();
        for (String questionId : state.getAskedQuestions()) {
            DialogueOption option = session.getCrimeCase().findDialogue(questionId).orElse(null);
            if (option != null && option.getSuspectId().equals(selected.getId())) {
                addBubble("Detective", option.getQuestion(), true, false);
                addBubble(selected.getName(), option.getAnswer(), false, false);
            }
        }
        scrollToEnd();
    }

    private void rebuildQuestions() {
        questionsBox.removeAll();
        try {
            List<DialogueOption> available = session.getAvailableQuestions(selected.getId());
            for (DialogueOption option : available) {
                boolean asked = session.getState().isAsked(option.getId());
                String prefix = option.isConfrontation()
                        ? "[Show " + session.getCrimeCase().displayNameOf(option.getRequiredEvidenceId()) + "]  " : "";
                GameButton button = new GameButton(Ui.html((asked ? "✔ " : "") + prefix + option.getQuestion(), 420),
                        option.isConfrontation() ? GameButton.Style.CONFRONT : GameButton.Style.QUESTION);
                button.setMaximumSize(new Dimension(Integer.MAX_VALUE, button.getPreferredSize().height));
                button.setAlignmentX(LEFT_ALIGNMENT);
                button.addActionListener(e -> ask(option));
                questionsBox.add(button);
                questionsBox.add(Box.createVerticalStrut(6));
            }
            int locked = session.getLockedQuestionCount(selected.getId());
            lockedLabel.setText(Ui.html(locked == 0 ? "All questions for this suspect are available."
                    : "LOCKED: " + locked + " more question(s) will unlock when you find related evidence.", 560));
        } catch (GameException e) {
            Dialogs.gameError(e);
        }
        questionsBox.revalidate();
        questionsBox.repaint();
    }

    private void ask(DialogueOption option) {
        try {
            boolean repeat = session.getState().isAsked(option.getId());
            session.ask(option.getId());
            if (option.isConfrontation() && !repeat) {
                AudioManager.get().play(AudioManager.Sfx.PAGE);
            }
            addBubble("Detective", option.getQuestion(), true, false);
            addBubble(selected.getName(), option.getAnswer(), false, true);
            rebuildQuestions();
            buildSuspectList();
            updateComposure();
            header.refresh();
            scrollToEnd();
        } catch (GameException e) {
            Dialogs.gameError(e);
        }
    }

    private void updateComposure() {
        long confrontations = selected.getDialogue().stream()
                .filter(d -> d.isConfrontation() && session.getState().isAsked(d.getId())).count();
        double composure = Math.max(0.1, 1.0 - confrontations * 0.28);
        composureBar.setValue(composure);
        composureLabel.setText("COMPOSURE  " + Math.round(composure * 100) + "%");
    }

    private void addBubble(String speaker, String text, boolean detective, boolean animate) {
        JLabel words = Ui.wrapped(animate ? " " : text, BUBBLE_WIDTH - 28, Palette.sans(Font.PLAIN, 14), Palette.TEXT);
        Card bubble = new Card(new BorderLayout(0, 3)).withPadding(8, 12, 9, 12)
                .withFill(detective ? Palette.alpha(Palette.blue, 46) : Palette.alpha(Palette.CHARCOAL, 235))
                .withOutline(detective ? Palette.alpha(Palette.blue, 170) : Palette.alpha(Palette.goldWarm, 110))
                .withRadius(12);
        bubble.add(Ui.label(speaker.toUpperCase(), Palette.sans(Font.BOLD, 10), detective ? Palette.blue : Palette.gold),
                BorderLayout.NORTH);
        bubble.add(words, BorderLayout.CENTER);
        JPanel row = Ui.transparent(new BorderLayout());
        row.setBorder(BorderFactory.createEmptyBorder(0, 0, 8, 0));
        row.add(bubble, detective ? BorderLayout.EAST : BorderLayout.WEST);
        row.setAlignmentX(LEFT_ALIGNMENT);
        chatBox.add(row);
        chatBox.revalidate();
        if (animate) {
            typing = Ui.typewriter(partial -> {
                Ui.setWrapped(words, partial.isEmpty() ? " " : partial, BUBBLE_WIDTH - 28);
                chatBox.revalidate();
                scrollToEnd();
            }, text, 2, this::scrollToEnd);
        }
    }

    private void scrollToEnd() {
        SwingUtilities.invokeLater(() -> {
            chatBox.revalidate();
            JScrollPane scroll = chatScroll;
            scroll.getVerticalScrollBar().setValue(scroll.getVerticalScrollBar().getMaximum());
        });
    }

    @SuppressWarnings("unused")
    private static Color unusedColour() {
        return Color.BLACK;
    }
}

// ======================================================================
// ui/InvestigationHeader.java
// ======================================================================
/**
 * InvestigationHeader - the bar shown on top of the four investigation screens: back button,
 * case name, the four tabs, progress, points, timer, Hint and Save.
 *
 * <p>The timer label listens to the {@link InvestigationClock}; the listener is added when the
 * header appears on screen and removed again when it disappears (no leaks).</p>
 */
class InvestigationHeader extends JPanel {

    private final Map<Screen, GameButton> tabs = new EnumMap<>(Screen.class);
    private final JLabel progressLabel = Ui.label("PROGRESS 0%", Palette.sans(Font.BOLD, 11), Palette.gold);
    private final Ui.Meter progressBar = new Ui.Meter(130, 8);
    private final JLabel scoreLabel = Ui.label("0", Palette.sans(Font.BOLD, 17), Palette.TEXT);
    private final JLabel timerLabel = Ui.label("00:00", Palette.sans(Font.BOLD, 20), Palette.gold);
    private final GameButton hintButton = new GameButton("Hint (3)");
    private final JPanel progressBox;
    private final LongConsumer clockListener = seconds -> timerLabel.setText(InvestigationClock.format(seconds));
    private Consumer<InvestigationService.Hint> hintHandler;

    public InvestigationHeader(Screen active) {
        super(new BorderLayout(14, 0));
        setOpaque(false);
        setBorder(BorderFactory.createEmptyBorder(8, 14, 8, 14));

        // left: back + case name
        GameButton back = new GameButton("<  Menu");
        back.addActionListener(e -> onBack());
        JLabel caseNumber = Ui.kicker("");
        JLabel caseTitle = Ui.label("", Palette.serif(Font.BOLD, 19), Palette.gold);
        GameContext.get().getSession().ifPresent(session -> {
            CrimeCase crimeCase = session.getCrimeCase();
            caseNumber.setText(crimeCase.getNumberLabel() + "  |  " + crimeCase.getDifficulty().getLabel().toUpperCase());
            caseTitle.setText(crimeCase.getTitle().toUpperCase());
        });
        JPanel left = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 12, 0));
        left.add(back);
        left.add(Ui.column(0, caseNumber, caseTitle));
        add(left, BorderLayout.WEST);

        // centre: tabs
        JPanel tabRow = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 4, 0));
        addTab(tabRow, Screen.CRIME_SCENE, "Crime Scene");
        addTab(tabRow, Screen.INTERROGATION, "Interrogation");
        addTab(tabRow, Screen.EVIDENCE_BOARD, "Evidence Board");
        addTab(tabRow, Screen.VERDICT, "Final Verdict");
        add(tabRow, BorderLayout.CENTER);

        // right: progress, points, time, hint, save
        progressBox = Ui.column(4, progressLabel, progressBar);
        JPanel points = Ui.column(0, Ui.label("POINTS", Palette.sans(Font.BOLD, 11), Palette.gold), scoreLabel);
        JPanel time = Ui.column(0, Ui.label("TIME", Palette.sans(Font.BOLD, 11), Palette.gold), timerLabel);
        hintButton.addActionListener(e -> onHint());
        GameButton save = new GameButton("Save", GameButton.Style.PRIMARY);
        save.setBorder(BorderFactory.createEmptyBorder(7, 16, 7, 16));
        save.addActionListener(e -> onSave());
        JPanel right = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 14, 0));
        right.add(progressBox);
        right.add(points);
        right.add(time);
        right.add(hintButton);
        right.add(save);
        add(right, BorderLayout.EAST);

        addComponentListener(new ComponentAdapter() {
            @Override
            public void componentResized(ComponentEvent e) {
                progressBox.setVisible(getWidth() > 1260);      // keep the bar uncluttered on narrow windows
            }
        });
        setActive(active);
        timerLabel.setText(InvestigationClock.format(InvestigationClock.getElapsed()));
        refresh();
    }

    private void addTab(JPanel row, Screen screen, String text) {
        GameButton tab = new GameButton(text, GameButton.Style.TAB);
        tab.addActionListener(e -> {
            if (Navigator.getCurrentScreen() != screen) {
                Navigator.goTo(screen);
            }
        });
        tabs.put(screen, tab);
        row.add(tab);
    }

    /** Highlights the tab of the screen that is open. */
    public void setActive(Screen screen) {
        tabs.forEach((s, button) -> button.setActive(s == screen));
    }

    public void setHintHandler(Consumer<InvestigationService.Hint> handler) {
        this.hintHandler = handler;
    }

    /** Updates points, progress and the hint counter from the investigation state. */
    public void refresh() {
        GameContext.get().getSession().ifPresent(session -> {
            scoreLabel.setText(String.valueOf(session.getRunningScore()));
            int percent = session.getProgressPercent();
            progressBar.setValue(percent / 100.0);
            progressLabel.setText("PROGRESS " + percent + "%");
            int hints = session.getHintsRemaining();
            hintButton.setText("Hint (" + hints + ")");
            hintButton.setEnabled(hints > 0);
            hintButton.setToolTipText("A hint costs " + ScoreCalculator.HINT_PENALTY + " points.");
        });
    }

    @Override
    public void addNotify() {
        super.addNotify();
        InvestigationClock.addListener(clockListener);
    }

    @Override
    public void removeNotify() {
        InvestigationClock.removeListener(clockListener);
        super.removeNotify();
    }

    @Override
    protected void paintComponent(Graphics g) {
        g.setColor(new Color(5, 8, 12, 235));
        g.fillRect(0, 0, getWidth(), getHeight());
        g.setColor(Palette.alpha(Palette.gold, 150));
        g.fillRect(0, getHeight() - 1, getWidth(), 1);
    }

    private void onHint() {
        GameContext.get().getSession().ifPresent(session -> {
            if (!Dialogs.confirm("Ask for a hint?", "A hint costs " + ScoreCalculator.HINT_PENALTY
                    + " points. You have " + session.getHintsRemaining() + " left for this case.", "Use Hint")) {
                return;
            }
            try {
                InvestigationService.Hint hint = session.useHint();
                refresh();
                if (hintHandler != null) {
                    hintHandler.accept(hint);
                } else {
                    Dialogs.info("Detective's hint", hint.getText());
                }
            } catch (GameException e) {
                Dialogs.gameError(e);
            }
        });
    }

    private void onSave() {
        try {
            GameContext.get().saveCurrentGame();
            Navigator.toast("Investigation saved.", "success");
        } catch (IOException e) {
            Dialogs.unexpected("Your progress could not be saved", e);
        }
    }

    private void onBack() {
        try {
            GameContext.get().saveCurrentGame();
            Navigator.toast("Progress saved. Use Continue Game to resume.", "info");
        } catch (IOException e) {
            Dialogs.unexpected("Your progress could not be saved", e);
            if (!Dialogs.confirm("Leave without saving?", "The investigation could not be saved. Leave anyway?", "Leave")) {
                return;
            }
        }
        GameContext.get().endSession();
        Navigator.goTo(Screen.MAIN_MENU);
    }
}

// ======================================================================
// ui/LeaderboardScreen.java
// ======================================================================
/**
 * LeaderboardScreen - the ranking read from data/leaderboard.txt (file handling), plus the
 * current detective's stats, achievements and the rank ladder.
 */
class LeaderboardScreen extends Backdrop {

    private static final String[] COLUMNS = {"RANK", "DETECTIVE NAME", "CASES SOLVED", "TOTAL SCORE", "DETECTIVE RANK"};

    private final GameContext context = GameContext.get();
    private final List<LeaderboardEntry> entries = new ArrayList<>();

    public LeaderboardScreen() {
        super("/images/backgrounds/office_blur.jpg", new BorderLayout(), false, 120);
        add(new TopBar("<  Back", e -> Navigator.goTo(Screen.MAIN_MENU),
                "Rankings are read from data/leaderboard.txt"), BorderLayout.NORTH);

        try {
            entries.addAll(context.getLeaderboardService().load());
        } catch (IOException e) {
            Dialogs.unexpected("The leaderboard file could not be read", e);
        }
        Optional<Detective> current = context.getCurrentPlayer();
        String currentName = current.map(Detective::getName).orElse("");

        JTable table = new JTable(new AbstractTableModel() {
            @Override
            public int getRowCount() {
                return entries.size();
            }

            @Override
            public int getColumnCount() {
                return COLUMNS.length;
            }

            @Override
            public String getColumnName(int column) {
                return COLUMNS[column];
            }

            @Override
            public Object getValueAt(int row, int column) {
                LeaderboardEntry e = entries.get(row);
                switch (column) {
                    case 0: return "#" + e.getPosition();
                    case 1: return e.getPlayerName();
                    case 2: return e.getCasesSolved() + " / 3";
                    case 3: return String.valueOf(e.getTotalScore());
                    default: return e.getRankTitle();
                }
            }
        });
        table.setRowHeight(40);
        table.setShowGrid(false);
        table.setIntercellSpacing(new Dimension(0, 0));
        table.setFillsViewportHeight(true);
        table.setBackground(Palette.alpha(Palette.BLACK, 0));
        table.setOpaque(false);
        table.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        table.setFocusable(false);
        table.setRowSelectionAllowed(false);
        table.setDefaultRenderer(Object.class, new DefaultTableCellRenderer() {
            @Override
            public Component getTableCellRendererComponent(JTable t, Object value, boolean selected,
                                                           boolean focus, int row, int column) {
                JLabel label = (JLabel) super.getTableCellRendererComponent(t, value, false, false, row, column);
                LeaderboardEntry entry = entries.get(row);
                boolean me = entry.getPlayerName().equalsIgnoreCase(currentName);
                label.setOpaque(true);
                label.setFont(column == 1 ? Palette.serif(Font.BOLD, 16) : Palette.sans(Font.PLAIN, 15));
                label.setBorder(BorderFactory.createEmptyBorder(0, 16, 0, 16));
                label.setForeground(me ? Palette.gold : entry.getPosition() <= 3 ? Palette.gold : Palette.TEXT);
                label.setBackground(me ? Palette.alpha(Palette.gold, 55)
                        : row % 2 == 0 ? new Color(255, 255, 255, 10) : new Color(0, 0, 0, 40));
                label.setHorizontalAlignment(column == 1 || column == 4 ? SwingConstants.LEFT : SwingConstants.CENTER);
                return label;
            }
        });
        JTableHeader header = table.getTableHeader();
        header.setReorderingAllowed(false);
        header.setPreferredSize(new Dimension(10, 38));
        header.setDefaultRenderer(new DefaultTableCellRenderer() {
            @Override
            public Component getTableCellRendererComponent(JTable t, Object value, boolean selected,
                                                           boolean focus, int row, int column) {
                JLabel label = (JLabel) super.getTableCellRendererComponent(t, value, false, false, row, column);
                label.setOpaque(true);
                label.setBackground(Palette.CHARCOAL);
                label.setForeground(Palette.gold);
                label.setFont(Palette.sans(Font.BOLD, 12));
                label.setBorder(BorderFactory.createEmptyBorder(0, 16, 0, 16));
                label.setHorizontalAlignment(column == 1 || column == 4 ? SwingConstants.LEFT : SwingConstants.CENTER);
                return label;
            }
        });
        int[] widths = {80, 230, 140, 140, 190};
        for (int i = 0; i < widths.length; i++) {
            table.getColumnModel().getColumn(i).setPreferredWidth(widths[i]);
        }

        JScrollPane scroll = new JScrollPane(table);
        scroll.setOpaque(false);
        scroll.getViewport().setOpaque(false);
        scroll.setBorder(BorderFactory.createLineBorder(Palette.alpha(Palette.goldWarm, 90)));

        Card tableCard = new Card(new BorderLayout(0, 12)).withPadding(16, 18, 16, 18);
        tableCard.add(Ui.title("DETECTIVE LEADERBOARD", 24), BorderLayout.NORTH);
        if (entries.isEmpty()) {
            tableCard.add(Ui.muted("No detectives have been ranked yet."), BorderLayout.CENTER);
        } else {
            tableCard.add(scroll, BorderLayout.CENTER);
        }

        // ---- side panel
        JPanel side = Ui.transparent(null);
        side.setLayout(new javax.swing.BoxLayout(side, javax.swing.BoxLayout.Y_AXIS));
        Card mine = new Card(new BorderLayout(0, 6));
        mine.add(Ui.kicker("Your detective"), BorderLayout.NORTH);
        if (current.isPresent()) {
            Detective detective = current.get();
            int position = entries.stream().filter(e -> e.getPlayerName().equalsIgnoreCase(detective.getName()))
                    .map(LeaderboardEntry::getPosition).findFirst().orElse(0);
            mine.add(Ui.column(4,
                    Ui.label(detective.getName(), Palette.serif(Font.BOLD, 24), Palette.TEXT),
                    Ui.label("Position #" + position, Palette.sans(Font.BOLD, 14), Palette.gold),
                    Ui.label(detective.getRank().getTitle(), Palette.sans(Font.PLAIN, 14), Palette.TEXT),
                    Ui.muted(detective.getTotalScore() + " points  |  " + detective.getCasesSolved() + " case(s) solved")),
                    BorderLayout.CENTER);
        } else {
            mine.add(Ui.column(4, Ui.label("No profile selected", Palette.serif(Font.BOLD, 20), Palette.TEXT),
                    Ui.muted("Create a profile from the main menu.")), BorderLayout.CENTER);
        }

        Card achievements = new Card(new BorderLayout(0, 6));
        achievements.add(Ui.kicker("Achievements"), BorderLayout.NORTH);
        JPanel achievementList = Ui.transparent(null);
        achievementList.setLayout(new javax.swing.BoxLayout(achievementList, javax.swing.BoxLayout.Y_AXIS));
        for (Achievement achievement : Achievement.values()) {
            boolean earned = current.map(d -> d.getAchievements().contains(achievement)).orElse(false);
            JLabel label = Ui.wrapped((earned ? "★  " : "☆  ") + achievement.getTitle() + "  -  "
                    + achievement.getDescription(), 290, Palette.sans(Font.PLAIN, 12),
                    earned ? Palette.gold : Palette.MUTED);
            label.setBorder(BorderFactory.createEmptyBorder(2, 0, 2, 0));
            achievementList.add(label);
        }
        achievements.add(achievementList, BorderLayout.CENTER);

        Card ranks = new Card(new BorderLayout(0, 6));
        ranks.add(Ui.kicker("Detective ranks"), BorderLayout.NORTH);
        JPanel rankList = Ui.transparent(null);
        rankList.setLayout(new javax.swing.BoxLayout(rankList, javax.swing.BoxLayout.Y_AXIS));
        for (DetectiveRank rank : DetectiveRank.values()) {
            rankList.add(Ui.label(rank.getTitle() + "  -  " + rank.getMinimumScore() + "+ pts",
                    Palette.sans(Font.PLAIN, 12), Palette.MUTED));
        }
        ranks.add(rankList, BorderLayout.CENTER);

        for (Card card : new Card[]{mine, achievements, ranks}) {
            card.setAlignmentX(Component.LEFT_ALIGNMENT);
            side.add(card);
            side.add(javax.swing.Box.createVerticalStrut(12));
        }
        side.setPreferredSize(new Dimension(340, 100));

        JPanel body = Ui.transparent(new BorderLayout(16, 0));
        body.setBorder(BorderFactory.createEmptyBorder(18, 22, 18, 22));
        body.add(tableCard, BorderLayout.CENTER);
        body.add(side, BorderLayout.EAST);
        add(body, BorderLayout.CENTER);
    }
}

// ======================================================================
// ui/LogicalCanvas.java
// ======================================================================
/**
 * LogicalCanvas - a drawing surface with a fixed "logical" size of 1600 x 900 that is scaled
 * (letter-boxed) to fit the window. The crime scene and the evidence board are authored once in
 * these logical coordinates, so hotspot and card positions stay correct at every window size.
 *
 * <p>Subclasses only implement {@link #paintLogical(Graphics2D)} and convert mouse positions
 * with {@link #toLogical(java.awt.Point)}.</p>
 */
abstract class LogicalCanvas extends JComponent {

    public static final int LOGICAL_WIDTH = 1600;
    public static final int LOGICAL_HEIGHT = 900;

    private double scale = 1;
    private double offsetX;
    private double offsetY;

    protected LogicalCanvas() {
        setOpaque(true);
        setBackground(new Color(5, 8, 12));
    }

    /** Draw the content in logical coordinates (0..1600, 0..900). */
    protected abstract void paintLogical(Graphics2D g);

    /** @return the position of a mouse point in logical coordinates */
    public Point2D toLogical(java.awt.Point point) {
        return new Point2D.Double((point.x - offsetX) / scale, (point.y - offsetY) / scale);
    }

    public double getScale() {
        return scale;
    }

    @Override
    protected void paintComponent(Graphics g0) {
        Graphics2D g = (Graphics2D) g0.create();
        g.setColor(getBackground());
        g.fillRect(0, 0, getWidth(), getHeight());
        scale = Math.min(getWidth() / (double) LOGICAL_WIDTH, getHeight() / (double) LOGICAL_HEIGHT);
        if (scale <= 0) {
            g.dispose();
            return;
        }
        offsetX = (getWidth() - LOGICAL_WIDTH * scale) / 2.0;
        offsetY = (getHeight() - LOGICAL_HEIGHT * scale) / 2.0;
        g.translate(offsetX, offsetY);
        g.scale(scale, scale);
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);
        g.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);
        g.clipRect(0, 0, LOGICAL_WIDTH, LOGICAL_HEIGHT);
        paintLogical(g);
        g.dispose();
    }
}

// ======================================================================
// ui/MainMenuScreen.java
// ======================================================================
/**
 * MainMenuScreen - the main menu with six buttons and the active detective profile.
 */
class MainMenuScreen extends Backdrop {

    private final GameContext context = GameContext.get();
    private final GameButton continueButton = new GameButton("CONTINUE GAME", GameButton.Style.MENU);
    private final JLabel profileName = Ui.label("", Palette.serif(Font.BOLD, 20), Palette.gold);
    private final JLabel profileDetails = Ui.muted("");
    private final GameButton profileButton = new GameButton("Switch Profile");

    public MainMenuScreen() {
        super("/images/backgrounds/menu.jpg", new BorderLayout(), true, 40);

        JPanel column = Ui.transparent(null);
        column.setLayout(new BoxLayout(column, BoxLayout.Y_AXIS));
        column.add(left(new GradientTitle("DETECTIVE", 78)));
        column.add(left(Ui.label("CRIME INVESTIGATION GAME", Palette.serif(Font.BOLD, 24), Palette.TEXT)));
        column.add(Box.createVerticalStrut(6));
        column.add(left(Ui.label("CASE FILES : THE HIDDEN TRUTH", Palette.serif(Font.PLAIN, 18), Palette.goldWarm)));
        column.add(Box.createVerticalStrut(22));

        column.add(menuButton(new GameButton("START INVESTIGATION", GameButton.Style.MENU), this::onStart));
        continueButton.addActionListener(e -> onContinue());
        column.add(Box.createVerticalStrut(12));
        column.add(left(continueButton));
        column.add(Box.createVerticalStrut(12));
        column.add(menuButton(new GameButton("CASE FILES", GameButton.Style.MENU), this::onCaseFiles));
        column.add(Box.createVerticalStrut(12));
        column.add(menuButton(new GameButton("LEADERBOARD", GameButton.Style.MENU), () -> Navigator.goTo(Screen.LEADERBOARD)));
        column.add(Box.createVerticalStrut(12));
        column.add(menuButton(new GameButton("SETTINGS", GameButton.Style.MENU), () -> Navigator.goTo(Screen.SETTINGS)));
        column.add(Box.createVerticalStrut(12));
        column.add(menuButton(new GameButton("EXIT", GameButton.Style.MENU), this::onExit));

        Card profileBar = new Card(new BorderLayout(14, 0)).withPadding(12, 16, 12, 16)
                .withFill(Palette.alpha(Palette.BLACK, 170)).withEntrance(780);
        JPanel profileText = Ui.column(2, Ui.kicker("Active detective"), profileName, profileDetails);
        profileBar.add(profileText, BorderLayout.CENTER);
        JPanel buttonHolder = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 0, 0));
        profileButton.addActionListener(e -> onProfile());
        buttonHolder.add(profileButton);
        profileBar.add(buttonHolder, BorderLayout.EAST);
        profileBar.setPreferredSize(new java.awt.Dimension(500, 96));
        column.add(Box.createVerticalStrut(22));
        column.add(left(profileBar));

        JPanel leftSide = Ui.transparent(new BorderLayout());
        leftSide.setBorder(BorderFactory.createEmptyBorder(30, 80, 16, 40));
        leftSide.add(column, BorderLayout.NORTH);
        javax.swing.JScrollPane menuScroll = new javax.swing.JScrollPane(leftSide,
                javax.swing.ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                javax.swing.ScrollPaneConstants.HORIZONTAL_SCROLLBAR_NEVER);
        menuScroll.setOpaque(false);
        menuScroll.getViewport().setOpaque(false);
        menuScroll.setBorder(null);
        menuScroll.getVerticalScrollBar().setUnitIncrement(24);
        add(menuScroll, BorderLayout.CENTER);

        JPanel footer = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 14, 8));
        footer.add(Ui.label("Java OOP Project  |  Batch 2026  |  v1.0", Palette.sans(Font.PLAIN, 11), Palette.MUTED));
        add(footer, BorderLayout.SOUTH);

        refreshProfile();
    }

    private static JComponentBox left(javax.swing.JComponent component) {
        return new JComponentBox(component);
    }

    /** Wrapper that keeps a component at its preferred size and left aligned in a vertical box. */
    private static final class JComponentBox extends JPanel {
        private JComponentBox(javax.swing.JComponent inner) {
            super(new FlowLayout(FlowLayout.LEFT, 0, 0));
            setOpaque(false);
            add(inner);
            setAlignmentX(Component.LEFT_ALIGNMENT);
        }

        @Override
        public java.awt.Dimension getMaximumSize() {
            return new java.awt.Dimension(Integer.MAX_VALUE, getPreferredSize().height);
        }
    }

    private JComponentBox menuButton(GameButton button, Runnable action) {
        button.addActionListener(e -> action.run());
        return left(button);
    }

    private void refreshProfile() {
        Optional<Detective> player = context.getCurrentPlayer();
        if (player.isPresent()) {
            Detective detective = player.get();
            profileName.setText(detective.getName());
            profileDetails.setText(detective.getRank().getTitle() + "  |  " + detective.getTotalScore()
                    + " pts  |  " + detective.getCasesSolved() + "/3 cases solved");
            profileButton.setText("Switch Profile");
        } else {
            profileName.setText("No detective selected");
            profileDetails.setText("Create a profile to start investigating.");
            profileButton.setText("Create Profile");
        }
        boolean hasSave = context.hasSavedGame();
        continueButton.setEnabled(hasSave);
        continueButton.setToolTipText(hasSave ? "Resume your saved investigation"
                : "No saved investigation for this detective yet.");
    }

    private void onStart() {
        if (context.getCurrentPlayer().isEmpty() && ProfileDialog.show().isEmpty()) {
            return;
        }
        Navigator.goTo(Screen.CASE_SELECTION);
    }

    private void onContinue() {
        if (!context.hasSavedGame()) {
            Dialogs.info("No saved game", "There is no saved investigation for this detective yet.");
            return;
        }
        Navigator.goTo(Screen.CONTINUE_GAME);
    }

    private void onCaseFiles() {
        context.setFocusedCaseId(null);
        Navigator.goTo(Screen.CASE_FILES);
    }

    private void onProfile() {
        ProfileDialog.show().ifPresent(d -> Navigator.toast("Welcome, Detective " + d.getName() + ".", "info"));
        refreshProfile();
    }

    private void onExit() {
        if (Dialogs.confirm("Exit game", "Close the case files and leave the game?", "Exit")) {
            DetectiveGame.shutdown();
            System.exit(0);
        }
    }
}

// ======================================================================
// ui/Navigator.java
// ======================================================================
/**
 * Navigator - the window of the game and the navigation between screens.
 *
 * <p>The window has three layers:</p>
 * <ul>
 *     <li><b>screen layer</b> - the current screen;</li>
 *     <li><b>overlay layer</b> - modal panels (case briefing, evidence file) shown on top;</li>
 *     <li><b>toast layer</b> - short notifications at the bottom.</li>
 * </ul>
 * <p>It also starts and stops the investigation clock depending on the screen.</p>
 */
final class Navigator {

    private static final Logger LOG = GameLogger.get(Navigator.class);

    private static JFrame frame;
    private static LayerRoot root;
    private static Screen currentScreen;
    private static JComponent currentView;
    private static boolean fullScreen;
    private static Rectangle windowedBounds;

    private Navigator() {
    }

    /** Lays out the layers so that the screen and the overlays fill the window. */
    private static final class LayerRoot extends JLayeredPane {
        @Override
        public void doLayout() {
            int y = getHeight() - 70;
            for (Component child : getComponents()) {
                int layer = getLayer(child);
                if (layer == JLayeredPane.POPUP_LAYER) {
                    Dimension size = child.getPreferredSize();
                    child.setBounds((getWidth() - size.width) / 2, y - size.height, size.width, size.height);
                    y -= size.height + 8;
                } else {
                    child.setBounds(0, 0, getWidth(), getHeight());
                }
            }
        }
    }

    /** Creates the window. Must be called on the Swing event thread. */
    public static void init(JFrame window, int width, int height) {
        frame = window;
        root = new LayerRoot();
        root.setOpaque(true);
        root.setBackground(Palette.BLACK);
        frame.setContentPane(root);
        frame.setSize(width, height);
        frame.setLocationRelativeTo(null);

        // F11 toggles full screen, ESC leaves it - from any screen.
        KeyboardFocusManager.getCurrentKeyboardFocusManager().addKeyEventDispatcher(event -> {
            if (event.getID() != KeyEvent.KEY_PRESSED) {
                return false;
            }
            if (event.getKeyCode() == KeyEvent.VK_F11) {
                setFullScreen(!fullScreen);
                return true;
            }
            if (event.getKeyCode() == KeyEvent.VK_ESCAPE && fullScreen
                    && SwingUtilities.getWindowAncestor(event.getComponent()) == frame) {
                setFullScreen(false);
                return true;
            }
            return false;
        });
    }

    public static JFrame frame() {
        return frame;
    }

    public static Screen getCurrentScreen() {
        return currentScreen;
    }

    // ------------------------------------------------------------------ navigation

    /** Replaces the current screen. Overlays are closed, the clock follows the screen type. */
    public static void goTo(Screen screen) {
        if (currentView instanceof ScreenController) {
            ((ScreenController) currentView).onHide();
        }
        InvestigationClock.stop();
        closeAllOverlays();
        GameButton.resetStagger();

        JComponent view;
        try {
            view = create(screen);
        } catch (RuntimeException e) {      // includes ResourceLoadException
            LOG.log(Level.SEVERE, "Screen " + screen + " could not be opened", e);
            Dialogs.unexpected("The screen " + screen + " could not be opened", e);
            if (screen != Screen.MAIN_MENU) {
                goTo(Screen.MAIN_MENU);
            }
            return;
        }
        if (currentView != null) {
            root.remove(currentView);
        }
        currentView = view;
        currentScreen = screen;
        plainScrolling(view);
        root.add(view, JLayeredPane.DEFAULT_LAYER);
        playVeil();
        root.revalidate();
        root.repaint();

        if (screen.isInvestigation()) {
            InvestigationClock.start();
        }
        if (view instanceof ScreenController) {
            ((ScreenController) view).onShow();
        }
        view.requestFocusInWindow();
    }

    /** A black layer that fades away over every new screen (smooth transition, never blocks clicks). */
    private static final class Veil extends JComponent {
        private final long start = Fx.millis();
        private final Timer timer;

        private Veil() {
            setOpaque(false);
            timer = new Timer(16, e -> {
                if (Fx.millis() - start > 480) {
                    ((Timer) e.getSource()).stop();
                    if (getParent() != null) {
                        getParent().remove(Veil.this);
                        root.repaint();
                    }
                } else {
                    repaint();
                }
            });
            timer.start();
        }

        @Override
        public boolean contains(int x, int y) {
            return false;
        }

        @Override
        protected void paintComponent(Graphics g) {
            double p = Fx.easeOut((Fx.millis() - start) / 480.0);
            g.setColor(new java.awt.Color(5, 8, 12, (int) (255 * (1 - p))));
            g.fillRect(0, 0, getWidth(), getHeight());
        }
    }

    private static void playVeil() {
        for (Component child : root.getComponents()) {
            if (child instanceof Veil) {
                ((Veil) child).timer.stop();
                root.remove(child);
            }
        }
        root.add(new Veil(), JLayeredPane.DRAG_LAYER);
    }

    /** Uses simple scrolling in every scroll pane (avoids half-drawn, duplicated pictures). */
    private static void plainScrolling(java.awt.Container container) {
        for (Component child : container.getComponents()) {
            if (child instanceof javax.swing.JScrollPane) {
                ((javax.swing.JScrollPane) child).getViewport()
                        .setScrollMode(javax.swing.JViewport.SIMPLE_SCROLL_MODE);
            }
            if (child instanceof java.awt.Container) {
                plainScrolling((java.awt.Container) child);
            }
        }
    }

    /** Factory: builds the screen object for each {@link Screen} value. */
    private static JComponent create(Screen screen) {
        switch (screen) {
            case SPLASH: return new SplashScreen();
            case MAIN_MENU: return new MainMenuScreen();
            case CASE_SELECTION: return new CaseSelectionScreen();
            case CASE_FILES: return new CaseFilesScreen();
            case CRIME_SCENE: return new CrimeSceneScreen();
            case INTERROGATION: return new InterrogationScreen();
            case EVIDENCE_BOARD: return new EvidenceBoardScreen();
            case VERDICT: return new VerdictScreen();
            case CASE_SOLVED: return new CaseSolvedScreen();
            case CASE_FAILED: return new CaseFailedScreen();
            case LEADERBOARD: return new LeaderboardScreen();
            case SETTINGS: return new SettingsScreen();
            case CONTINUE_GAME: return new ContinueGameScreen();
            default: throw new IllegalArgumentException("Unknown screen " + screen);
        }
    }

    // ------------------------------------------------------------------ overlays

    /** The dark, click-blocking layer that holds an overlay panel. */
    private static final class Scrim extends JPanel {
        private final long born = Fx.millis();
        private final Timer pop;

        private Scrim(JComponent content) {
            super(new GridBagLayout());
            setOpaque(false);
            add(content);
            // Swallow mouse events so the screen below cannot be clicked.
            addMouseListener(new MouseAdapter() { });
            addMouseMotionListener(new MouseAdapter() { });
            pop = new Timer(16, e -> {
                if (Fx.millis() - born > 360) {
                    ((Timer) e.getSource()).stop();
                }
                repaint();
            });
            pop.start();
        }

        @Override
        public void removeNotify() {
            pop.stop();
            super.removeNotify();
        }

        private double progress() {
            return Math.min(1.0, (Fx.millis() - born) / 340.0);
        }

        @Override
        protected void paintComponent(java.awt.Graphics g) {
            g.setColor(new java.awt.Color(3, 6, 10, (int) (190 * Fx.easeOut(progress()))));
            g.fillRect(0, 0, getWidth(), getHeight());
        }

        /** The dialog fades in and pops up with a small overshoot. */
        @Override
        protected void paintChildren(java.awt.Graphics g0) {
            double p = progress();
            if (p >= 1.0) {
                super.paintChildren(g0);
                return;
            }
            Graphics2D g = (Graphics2D) g0.create();
            double s = 0.90 + 0.10 * Fx.easeBack(p);
            g.translate(getWidth() / 2.0, getHeight() / 2.0);
            g.scale(s, s);
            g.translate(-getWidth() / 2.0, -getHeight() / 2.0);
            g.setComposite(java.awt.AlphaComposite.SrcOver.derive((float) Fx.easeOut(Math.min(1.0, p * 1.6))));
            super.paintChildren(g);
            g.dispose();
        }
    }

    /** Shows a modal panel on top of the current screen. @return a handle for {@link #closeOverlay} */
    public static JComponent showOverlay(JComponent content) {
        Scrim scrim = new Scrim(content);
        root.add(scrim, JLayeredPane.MODAL_LAYER);
        root.revalidate();
        root.repaint();
        return scrim;
    }

    public static void closeOverlay(JComponent overlay) {
        if (overlay != null && overlay.getParent() == root) {
            root.remove(overlay);
            root.revalidate();
            root.repaint();
        }
    }

    private static void closeAllOverlays() {
        if (root == null) {
            return;
        }
        List<Component> remove = new ArrayList<>();
        for (Component child : root.getComponents()) {
            if (root.getLayer(child) == JLayeredPane.MODAL_LAYER) {
                remove.add(child);
            }
        }
        remove.forEach(root::remove);
    }

    // ------------------------------------------------------------------ toast

    /**
     * Shows a short notification at the bottom of the window.
     *
     * @param style "success", "error" or "info"
     */
    public static void toast(String message, String style) {
        if (root == null) {
            return;
        }
        java.awt.Color accent = "success".equals(style) ? Palette.GREEN
                : "error".equals(style) ? new java.awt.Color(0xD85A66) : Palette.gold;
        JLabel label = new JLabel(Ui.html(message, 520));
        label.setFont(Palette.sans(java.awt.Font.BOLD, 13));
        label.setForeground("error".equals(style) ? new java.awt.Color(0xF2C2C6)
                : "success".equals(style) ? new java.awt.Color(0xBEE3C4) : Palette.gold);
        label.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(accent, 2, true),
                BorderFactory.createEmptyBorder(10, 16, 10, 16)));
        label.setOpaque(true);
        label.setBackground(new java.awt.Color(11, 16, 23));
        root.add(label, JLayeredPane.POPUP_LAYER);
        root.revalidate();
        root.repaint();
        Timer remove = new Timer(3200, e -> {
            root.remove(label);
            root.revalidate();
            root.repaint();
        });
        remove.setRepeats(false);
        remove.start();
    }

    // ------------------------------------------------------------------ settings

    /** Applies display settings (theme colours, full screen) and the audio volumes. */
    public static void applySettings(GameSettings settings) {
        Palette.apply(settings.getTheme());
        AudioManager.get().setMusicVolume(settings.getMusicVolume());
        AudioManager.get().setSfxVolume(settings.getSfxVolume());
        if (frame != null) {
            setFullScreen(settings.isFullScreen());
        }
    }

    /** Switches between a normal window and a full-screen window. */
    public static void setFullScreen(boolean on) {
        if (frame == null || fullScreen == on) {
            return;
        }
        fullScreen = on;
        GraphicsDevice device = GraphicsEnvironment.getLocalGraphicsEnvironment().getDefaultScreenDevice();
        boolean visible = frame.isVisible();
        if (on) {
            windowedBounds = frame.getBounds();
        }
        try {
            frame.dispose();
            frame.setUndecorated(on);
            if (on && device.isFullScreenSupported()) {
                device.setFullScreenWindow(frame);
            } else {
                device.setFullScreenWindow(null);
                if (on) {
                    frame.setExtendedState(JFrame.MAXIMIZED_BOTH);
                } else if (windowedBounds != null) {
                    frame.setExtendedState(JFrame.NORMAL);
                    frame.setBounds(windowedBounds);
                }
            }
            if (visible) {
                frame.setVisible(true);
            }
        } catch (RuntimeException e) {
            LOG.log(Level.WARNING, "Full screen could not be switched", e);
            fullScreen = !on;
        }
        // Keep the player's choice in sync when F11 is used.
        try {
            GameSettings settings = GameContext.get().getSettings().copy();
            settings.setFullScreen(fullScreen);
            GameContext.get().saveSettings(settings);
        } catch (Exception e) {
            LOG.log(Level.FINE, "Full screen preference not saved: " + e.getMessage());
        }
    }

    /** @return the loaded window icon, or {@code null} */
    public static java.awt.Image appIcon() {
        try {
            return ResourceLoader.image("/icons/app_icon.png");
        } catch (RuntimeException e) {
            return null;
        }
    }
}

// ======================================================================
// ui/Palette.java
// ======================================================================
/**
 * Palette - colours and fonts of the game.
 *
 * <p>The two themes (Midnight Gold and Noir Crimson) only swap the accent colours; the rest of
 * the noir look stays the same. {@link #apply(Theme)} is called when the settings change, and
 * every screen that is built afterwards uses the new accent colours.</p>
 */
final class Palette {

    public static final Color BLACK = new Color(0x0B1017);
    public static final Color NAVY = new Color(0x101820);
    public static final Color CHARCOAL = new Color(0x202A34);
    public static final Color RED = new Color(0xA83B45);
    public static final Color GREEN = new Color(0x6FB07A);
    public static final Color TEXT = new Color(0xE6EBF0);
    public static final Color MUTED = new Color(0x9AA6B2);
    public static final Color STRING_RED = new Color(0xC0303C);

    /** Accent colours - these change with the theme. */
    public static Color gold = new Color(0xD8B676);
    public static Color goldWarm = new Color(0xC6A56C);
    public static Color blue = new Color(0x4E91C4);

    private static final Set<String> FAMILIES = new HashSet<>(Arrays.asList(
            GraphicsEnvironment.getLocalGraphicsEnvironment().getAvailableFontFamilyNames()));

    private static final String SERIF = pick("Georgia", "Palatino Linotype", "Book Antiqua", Font.SERIF);
    private static final String SANS = pick("Segoe UI", "Helvetica Neue", "Arial", Font.SANS_SERIF);

    private Palette() {
    }

    private static String pick(String... candidates) {
        for (String name : candidates) {
            if (FAMILIES.contains(name) || name.equals(Font.SERIF) || name.equals(Font.SANS_SERIF)) {
                return name;
            }
        }
        return Font.SANS_SERIF;
    }

    /** Switches the accent colours to the chosen theme. */
    public static void apply(Theme theme) {
        if (theme == Theme.NOIR) {
            gold = new Color(0xE0727B);
            goldWarm = new Color(0xB9424D);
            blue = new Color(0x8FA8C0);
        } else {
            gold = new Color(0xD8B676);
            goldWarm = new Color(0xC6A56C);
            blue = new Color(0x4E91C4);
        }
    }

    public static Font serif(int style, float size) {
        return new Font(SERIF, style, Math.round(size));
    }

    public static Font sans(int style, float size) {
        return new Font(SANS, style, Math.round(size));
    }

    /** @return the colour with a different opacity (0-255) */
    public static Color alpha(Color color, int alpha) {
        return new Color(color.getRed(), color.getGreen(), color.getBlue(), Math.max(0, Math.min(255, alpha)));
    }
}

// ======================================================================
// ui/ProfileDialog.java
// ======================================================================
/**
 * ProfileDialog - choose an existing detective profile or create a new one.
 *
 * <p>Name rules are enforced by the model ({@code Detective.validateName}); a rejected name
 * throws {@link IllegalArgumentException}, which is shown under the text field instead of
 * closing the dialog.</p>
 */
final class ProfileDialog {

    private ProfileDialog() {
    }

    /** @return the chosen or newly created profile, or empty if the player cancelled */
    public static Optional<Detective> show() {
        GameContext context = GameContext.get();
        final Detective[] chosen = new Detective[1];

        DefaultListModel<Detective> model = new DefaultListModel<>();
        context.getPlayerService().getPlayers().forEach(model::addElement);
        JList<Detective> list = new JList<>(model);
        list.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        list.setBackground(new Color(5, 8, 12));
        list.setFixedCellHeight(30);
        list.setCellRenderer(new DefaultListCellRenderer() {
            @Override
            public Component getListCellRendererComponent(JList<?> l, Object value, int index,
                                                          boolean selected, boolean focus) {
                JLabel label = (JLabel) super.getListCellRendererComponent(l, value, index, selected, focus);
                Detective d = (Detective) value;
                label.setText(d.getName() + "   -   " + d.getRank().getTitle() + "   (" + d.getTotalScore() + " pts)");
                label.setFont(Palette.sans(Font.PLAIN, 14));
                label.setBorder(BorderFactory.createEmptyBorder(0, 10, 0, 10));
                label.setForeground(selected ? Palette.BLACK : Palette.TEXT);
                label.setBackground(selected ? Palette.gold : new Color(5, 8, 12));
                return label;
            }
        });
        context.getCurrentPlayer().ifPresent(current -> {
            for (int i = 0; i < model.size(); i++) {
                if (model.get(i).getName().equalsIgnoreCase(current.getName())) {
                    list.setSelectedIndex(i);
                }
            }
        });
        JScrollPane scroll = new JScrollPane(list);
        scroll.setPreferredSize(new Dimension(470, 150));
        scroll.setBorder(BorderFactory.createLineBorder(Palette.alpha(Palette.goldWarm, 150)));

        JTextField nameField = new JTextField();
        nameField.setFont(Palette.sans(Font.PLAIN, 14));
        nameField.setBackground(new Color(5, 8, 12));
        nameField.setForeground(Palette.TEXT);
        nameField.setCaretColor(Palette.gold);
        nameField.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(Palette.alpha(Palette.goldWarm, 150)),
                BorderFactory.createEmptyBorder(6, 8, 6, 8)));
        JLabel hint = Ui.muted("New detective name: 3-16 letters, digits or _");
        JLabel feedback = Ui.label(" ", Palette.sans(Font.PLAIN, 13), new Color(0xF08A8A));

        JPanel body = Ui.transparent(new BorderLayout(0, 8));
        JPanel top = Ui.column(6, Ui.kicker("Existing profiles"), scroll);
        JPanel bottom = Ui.column(6, Ui.kicker("Or create a new detective"), nameField, hint, feedback);
        body.add(top, BorderLayout.NORTH);
        body.add(bottom, BorderLayout.CENTER);

        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        GameButton createButton = new GameButton("Create Profile", GameButton.Style.PRIMARY);
        GameButton selectButton = new GameButton("Select Profile");
        GameButton cancelButton = new GameButton("Cancel");
        buttons.add(createButton);
        buttons.add(selectButton);
        buttons.add(cancelButton);

        JDialog dialog = Dialogs.shell("Detective Profiles", body, buttons);

        selectButton.addActionListener(e -> {
            Detective picked = list.getSelectedValue();
            if (picked == null) {
                feedback.setText("Select a profile from the list first.");
                return;
            }
            try {
                context.selectPlayer(picked.getName());
                chosen[0] = picked;
                dialog.dispose();
            } catch (IllegalArgumentException ex) {
                feedback.setText(ex.getMessage());
            } catch (IOException ex) {
                Dialogs.unexpected("Your profile choice could not be saved", ex);
            }
        });
        Runnable create = () -> {
            try {
                chosen[0] = context.createAndSelectPlayer(nameField.getText());
                dialog.dispose();
            } catch (IllegalArgumentException ex) {
                feedback.setText(ex.getMessage());      // invalid or duplicate name
            } catch (IOException ex) {
                Dialogs.unexpected("The new profile could not be saved", ex);
            }
        };
        createButton.addActionListener(e -> create.run());
        nameField.addActionListener(e -> create.run());
        list.addMouseListener(new java.awt.event.MouseAdapter() {
            @Override
            public void mouseClicked(java.awt.event.MouseEvent e) {
                if (e.getClickCount() == 2) {
                    selectButton.doClick();
                }
            }
        });
        cancelButton.addActionListener(e -> dialog.dispose());

        Dialogs.showCentered(dialog);
        return Optional.ofNullable(chosen[0]);
    }
}

// ======================================================================
// ui/SettingsScreen.java
// ======================================================================
/**
 * SettingsScreen - music and effect volume, window mode, difficulty and theme. The values are
 * validated by {@link GameSettings} and stored in data/settings.txt.
 */
class SettingsScreen extends Backdrop {

    private final GameContext context = GameContext.get();
    private final JSlider musicSlider = slider();
    private final JSlider sfxSlider = slider();
    private final JLabel musicValue = valueLabel();
    private final JLabel sfxValue = valueLabel();
    private final JRadioButton windowed = radio("Windowed");
    private final JRadioButton fullScreen = radio("Full Screen");
    private final JComboBox<GameDifficulty> difficultyBox = new JComboBox<>(GameDifficulty.values());
    private final JComboBox<Theme> themeBox = new JComboBox<>(Theme.values());
    private GameSettings draft;

    public SettingsScreen() {
        super("/images/backgrounds/office_blur.jpg", new BorderLayout(), false, 120);
        add(new TopBar("<  Back", e -> onBack(), null), BorderLayout.NORTH);

        ButtonGroup mode = new ButtonGroup();
        mode.add(windowed);
        mode.add(fullScreen);
        styleCombo(difficultyBox);
        styleCombo(themeBox);

        musicSlider.addChangeListener(e -> {
            musicValue.setText(musicSlider.getValue() + "%");
            AudioManager.get().setMusicVolume(musicSlider.getValue() / 100.0);
        });
        sfxSlider.addChangeListener(e -> {
            sfxValue.setText(sfxSlider.getValue() + "%");
            AudioManager.get().setSfxVolume(sfxSlider.getValue() / 100.0);
        });
        sfxSlider.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseReleased(MouseEvent e) {
                AudioManager.get().play(AudioManager.Sfx.COLLECT);
            }
        });

        JPanel form = Ui.transparent(new GridBagLayout());
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(9, 0, 9, 14);
        c.anchor = GridBagConstraints.WEST;
        int row = 0;
        addRow(form, c, row++, "Music Volume", musicSlider, musicValue);
        addRow(form, c, row++, "Sound Effects", sfxSlider, sfxValue);
        JPanel modeRow = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 14, 0));
        modeRow.add(windowed);
        modeRow.add(fullScreen);
        addRow(form, c, row++, "Screen Mode", modeRow, null);
        addRow(form, c, row++, "Difficulty", difficultyBox, null);
        addRow(form, c, row++, "Theme", themeBox, null);

        JLabel note = Ui.wrapped("Difficulty sets the number of hints and accusation attempts. It applies to the next "
                + "investigation you start or continue. Settings are stored in data/settings.txt.",
                520, Palette.sans(Font.PLAIN, 13), Palette.MUTED);

        GameButton reset = new GameButton("Reset Defaults");
        GameButton save = new GameButton("Save Settings", GameButton.Style.PRIMARY);
        reset.addActionListener(e -> onReset());
        save.addActionListener(e -> onSave());
        JPanel buttons = Ui.transparent(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        buttons.add(reset);
        buttons.add(save);

        Card card = new Card(new BorderLayout(0, 14)).withPadding(26, 32, 24, 32);
        card.add(Ui.title("SETTINGS", 32), BorderLayout.NORTH);
        JPanel middle = Ui.transparent(new BorderLayout(0, 10));
        middle.add(form, BorderLayout.NORTH);
        middle.add(note, BorderLayout.CENTER);
        card.add(middle, BorderLayout.CENTER);
        card.add(buttons, BorderLayout.SOUTH);
        card.setPreferredSize(new Dimension(640, 480));

        JPanel centre = Ui.transparent(new GridBagLayout());
        centre.add(card);
        add(centre, BorderLayout.CENTER);

        load(context.getSettings().copy());
    }

    private static void addRow(JPanel form, GridBagConstraints c, int row, String name, Component control, JLabel value) {
        c.gridy = row;
        c.gridx = 0;
        c.weightx = 0;
        form.add(Ui.label(name, Palette.sans(Font.BOLD, 14), Palette.gold), c);
        c.gridx = 1;
        c.weightx = 1;
        form.add(control, c);
        if (value != null) {
            c.gridx = 2;
            c.weightx = 0;
            form.add(value, c);
        }
    }

    private static JSlider slider() {
        JSlider slider = new JSlider(0, 100, 50);
        slider.setOpaque(false);
        slider.setPreferredSize(new Dimension(280, 28));
        slider.setFocusable(false);
        return slider;
    }

    private static JLabel valueLabel() {
        JLabel label = Ui.label("0%", Palette.sans(Font.BOLD, 14), Palette.TEXT);
        label.setPreferredSize(new Dimension(48, 20));
        return label;
    }

    private static JRadioButton radio(String text) {
        JRadioButton radio = new JRadioButton(text);
        radio.setOpaque(false);
        radio.setForeground(Palette.TEXT);
        radio.setFont(Palette.sans(Font.PLAIN, 14));
        radio.setFocusPainted(false);
        return radio;
    }

    private static <T> void styleCombo(JComboBox<T> box) {
        box.setFont(Palette.sans(Font.PLAIN, 14));
        box.setBackground(Palette.CHARCOAL);
        box.setForeground(Palette.TEXT);
        box.setPreferredSize(new Dimension(260, 32));
        box.setFocusable(false);
        box.setRenderer(new DefaultListCellRenderer() {
            @Override
            public Component getListCellRendererComponent(JList<?> list, Object value, int index,
                                                          boolean selected, boolean focus) {
                JLabel label = (JLabel) super.getListCellRendererComponent(list, value, index, selected, focus);
                label.setBackground(selected ? Palette.gold : Palette.CHARCOAL);
                label.setForeground(selected ? Palette.BLACK : Palette.TEXT);
                label.setBorder(BorderFactory.createEmptyBorder(4, 8, 4, 8));
                return label;
            }
        });
    }

    private void load(GameSettings settings) {
        draft = settings;
        musicSlider.setValue((int) Math.round(settings.getMusicVolume() * 100));
        sfxSlider.setValue((int) Math.round(settings.getSfxVolume() * 100));
        musicValue.setText(musicSlider.getValue() + "%");
        sfxValue.setText(sfxSlider.getValue() + "%");
        (settings.isFullScreen() ? fullScreen : windowed).setSelected(true);
        difficultyBox.setSelectedItem(settings.getDifficulty());
        themeBox.setSelectedItem(settings.getTheme());
    }

    private GameSettings readControls() {
        GameSettings settings = draft.copy();
        settings.setMusicVolume(musicSlider.getValue() / 100.0);
        settings.setSfxVolume(sfxSlider.getValue() / 100.0);
        settings.setFullScreen(fullScreen.isSelected());
        settings.setDifficulty((GameDifficulty) difficultyBox.getSelectedItem());
        settings.setTheme((Theme) themeBox.getSelectedItem());
        return settings;
    }

    private boolean isDirty() {
        return !context.getSettings().toRecordLines().equals(readControls().toRecordLines());
    }

    private void onSave() {
        try {
            GameSettings settings = readControls();
            Theme before = context.getSettings().getTheme();
            context.saveSettings(settings);
            Navigator.applySettings(settings);
            draft = settings.copy();
            Navigator.toast("Settings saved.", "success");
            if (before != settings.getTheme()) {
                Navigator.goTo(Screen.SETTINGS);      // rebuild with the new theme colours
            }
        } catch (IllegalArgumentException e) {
            Dialogs.error("Invalid setting", e.getMessage());
        } catch (IOException e) {
            Dialogs.unexpected("The settings could not be saved", e);
        }
    }

    private void onReset() {
        if (!Dialogs.confirm("Reset settings", "Restore the default audio, display and gameplay settings?", "Reset")) {
            return;
        }
        GameSettings defaults = context.getSettings().copy();
        defaults.resetToDefaults();
        load(defaults);
        onSave();
    }

    private void onBack() {
        if (isDirty() && !Dialogs.confirm("Discard changes?", "You have unsaved settings. Leave without saving?", "Discard")) {
            return;
        }
        GameSettings saved = context.getSettings();
        AudioManager.get().setMusicVolume(saved.getMusicVolume());
        AudioManager.get().setSfxVolume(saved.getSfxVolume());
        Navigator.goTo(Screen.MAIN_MENU);
    }

    @SuppressWarnings("unused")
    private static Color unused() {
        return Color.BLACK;
    }
}

// ======================================================================
// ui/SplashScreen.java
// ======================================================================
/**
 * SplashScreen - the cinematic start screen. While the logo is shown a background thread
 * pre-loads every picture of every case (so later screens open instantly); the progress bar
 * shows how far it is. The splash lasts at least 3.4 seconds and can be skipped with a click
 * once loading is done.
 */
class SplashScreen extends Backdrop implements ScreenController {

    private static final Logger LOG = GameLogger.get(SplashScreen.class);
    private static final long MINIMUM_MILLIS = 3400;
    private static final String[] MESSAGES = {
            "Opening the case files...", "Dusting for fingerprints...", "Reviewing CCTV footage...",
            "Interviewing witnesses...", "Pinning clues to the board...", "Ready, Detective."};

    private final Ui.Meter meter = new Ui.Meter(420, 8);
    private final JLabel status = Ui.label(MESSAGES[0], Palette.sans(Font.PLAIN, 14), Palette.MUTED);
    private final long started = System.currentTimeMillis();
    private final Timer timer;
    private volatile int loaded;
    private volatile boolean loadingDone;
    private int total = 1;
    private boolean finished;

    public SplashScreen() {
        super("/images/backgrounds/splash.jpg", new GridBagLayout(), false, 80);

        GradientTitle title = new GradientTitle("DETECTIVE", 104);
        JLabel subtitle = Ui.label("CRIME INVESTIGATION GAME", Palette.serif(Font.BOLD, 26), Palette.TEXT);
        JLabel tagline = Ui.label("CASE FILES : THE HIDDEN TRUTH", Palette.serif(Font.PLAIN, 19), Palette.goldWarm);
        JLabel skip = Ui.label("Click to skip", Palette.sans(Font.PLAIN, 12), Palette.alpha(Palette.MUTED, 170));

        JPanel column = Ui.transparent(null);
        column.setLayout(new BoxLayout(column, BoxLayout.Y_AXIS));
        for (JLabel label : new JLabel[]{subtitle, tagline, status, skip}) {
            label.setAlignmentX(Component.CENTER_ALIGNMENT);
        }
        title.setAlignmentX(Component.CENTER_ALIGNMENT);
        meter.setAlignmentX(Component.CENTER_ALIGNMENT);
        meter.setMaximumSize(new Dimension(420, 8));
        column.add(title);
        column.add(subtitle);
        column.add(Box.createVerticalStrut(8));
        column.add(tagline);
        column.add(Box.createVerticalStrut(70));
        column.add(meter);
        column.add(Box.createVerticalStrut(12));
        column.add(status);
        column.add(Box.createVerticalStrut(6));
        column.add(skip);
        add(column);

        setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                if (loadingDone) {
                    finish();
                }
            }
        });

        List<String> paths = new ArrayList<>();
        for (CrimeCase crimeCase : GameContext.get().getCaseRepository().getAll()) {
            paths.add(crimeCase.getCoverImage());
            paths.add(crimeCase.getSceneImage());
            for (Suspect suspect : crimeCase.getSuspects()) {
                paths.add(suspect.getPortraitPath());
            }
            for (Evidence evidence : crimeCase.getEvidence()) {
                paths.add(evidence.getImagePath());
            }
        }
        total = Math.max(1, paths.size());
        Thread loader = new Thread(() -> {
            try {
                for (String path : paths) {
                    ResourceLoader.image(path);      // fills the image cache
                    loaded++;
                }
            } catch (RuntimeException e) {
                LOG.log(Level.WARNING, "Pre-loading failed", e);
            } finally {
                loadingDone = true;
            }
        }, "asset-preloader");
        loader.setDaemon(true);
        loader.start();

        timer = new Timer(40, e -> update());
        timer.start();
    }

    private void update() {
        double time = Math.min(1.0, (System.currentTimeMillis() - started) / (double) MINIMUM_MILLIS);
        double work = loadingDone ? 1.0 : loaded / (double) total;
        double progress = Math.min(time, work);
        meter.setValue(progress);
        status.setText(MESSAGES[Math.min(MESSAGES.length - 1, (int) (progress * MESSAGES.length))]);
        if (progress >= 0.999) {
            finish();
        }
    }

    private void finish() {
        if (finished) {
            return;
        }
        finished = true;
        timer.stop();
        Navigator.goTo(Screen.MAIN_MENU);
    }

    @Override
    public void onHide() {
        timer.stop();
    }
}

// ======================================================================
// ui/TopBar.java
// ======================================================================
/**
 * TopBar - the thin header of the menu-type screens: a Back button on the left and an
 * optional short text on the right.
 */
class TopBar extends JPanel {

    public TopBar(String backText, ActionListener onBack, String rightText) {
        super(new BorderLayout());
        setOpaque(false);
        setBorder(BorderFactory.createEmptyBorder(10, 16, 10, 22));
        GameButton back = new GameButton(backText);
        back.addActionListener(onBack);
        JPanel left = Ui.transparent(new java.awt.FlowLayout(java.awt.FlowLayout.LEFT, 0, 0));
        left.add(back);
        add(left, BorderLayout.WEST);
        if (rightText != null && !rightText.isEmpty()) {
            add(Ui.label(rightText, Palette.sans(Font.PLAIN, 14), Palette.MUTED), BorderLayout.EAST);
        }
    }

    @Override
    protected void paintComponent(Graphics g) {
        g.setColor(new Color(5, 8, 12, 215));
        g.fillRect(0, 0, getWidth(), getHeight());
        g.setColor(Palette.alpha(Palette.gold, 150));
        g.fillRect(0, getHeight() - 1, getWidth(), 1);
    }
}

// ======================================================================
// ui/Ui.java
// ======================================================================
/**
 * Ui - small factory methods and helper components shared by all screens.
 */
final class Ui {

    private static final Map<BufferedImage, Map<String, BufferedImage>> COVER_CACHE = new WeakHashMap<>();

    private Ui() {
    }

    // ------------------------------------------------------------------ labels

    public static JLabel label(String text, Font font, Color color) {
        JLabel label = new JLabel(text);
        label.setFont(font);
        label.setForeground(color);
        return label;
    }

    /** Small gold caps heading, e.g. "EVIDENCE FOUND". */
    public static JLabel kicker(String text) {
        return label(text.toUpperCase(), Palette.sans(Font.BOLD, 11), Palette.gold);
    }

    /** Serif gold title. */
    public static JLabel title(String text, float size) {
        return label(text, Palette.serif(Font.BOLD, size), Palette.gold);
    }

    public static JLabel muted(String text) {
        return label(text, Palette.sans(Font.PLAIN, 13), Palette.MUTED);
    }

    public static JLabel text(String text, float size) {
        return label(text, Palette.sans(Font.PLAIN, size), Palette.TEXT);
    }

    /** A label that wraps its text at the given pixel width. */
    public static JLabel body(String text, int width) {
        return wrapped(text, width, Palette.sans(Font.PLAIN, 14), Palette.TEXT);
    }

    public static JLabel wrapped(String text, int width, Font font, Color color) {
        JLabel label = new JLabel(html(text, width));
        label.setFont(font);
        label.setForeground(color);
        label.setVerticalAlignment(JLabel.TOP);
        return label;
    }

    /** Like {@link #wrapped} but with centred lines. */
    public static JLabel wrappedCentered(String text, int width, Font font, Color color) {
        JLabel label = wrapped(text, width, font, color);
        label.setText(html(text, width).replace("<td>", "<td align='center'>"));
        label.setHorizontalAlignment(JLabel.CENTER);
        return label;
    }

    /** Re-sets the text of a wrapped label (used by the typewriter effect). */
    public static void setWrapped(JLabel label, String text, int width) {
        label.setText(html(text, width));
    }

    /** @return the text as HTML that wraps at {@code width} pixels (the text is escaped). */
    public static String html(String text, int width) {
        String safe = text == null ? "" : text
                .replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
                .replace("\n", "<br>");
        return "<html><table width='" + width + "' cellpadding='0' cellspacing='0'><tr><td>" + safe
                + "</td></tr></table></html>";
    }

    // ------------------------------------------------------------------ layout helpers

    public static JPanel transparent(java.awt.LayoutManager layout) {
        JPanel panel = new JPanel(layout);
        panel.setOpaque(false);
        return panel;
    }

    /** A vertical stack of components with a gap between them, aligned left. */
    public static JPanel column(int gap, Component... items) {
        JPanel panel = transparent(null);
        panel.setLayout(new BoxLayout(panel, BoxLayout.Y_AXIS));
        boolean first = true;
        for (Component item : items) {
            if (!first && gap > 0) {
                panel.add(Box.createVerticalStrut(gap));
            }
            ((JComponent) item).setAlignmentX(Component.LEFT_ALIGNMENT);
            panel.add(item);
            first = false;
        }
        return panel;
    }

    /** A horizontal row of components, vertically centred. */
    public static JPanel row(int gap, Component... items) {
        JPanel panel = transparent(new FlowLayout(FlowLayout.LEFT, gap, 0));
        for (Component item : items) {
            panel.add(item);
        }
        return panel;
    }

    /** Panel heading: serif gold text with a thin line under it. */
    public static JComponent sectionHeader(String text) {
        JPanel panel = new JPanel(new java.awt.BorderLayout(0, 6)) {
            @Override
            public Dimension getMaximumSize() {
                return new Dimension(Integer.MAX_VALUE, getPreferredSize().height);
            }
        };
        panel.setOpaque(false);
        JLabel label = label(text.toUpperCase(), Palette.serif(Font.BOLD, 17), Palette.gold);
        panel.add(label, java.awt.BorderLayout.NORTH);
        JComponent line = new JComponent() {
            @Override
            protected void paintComponent(Graphics g) {
                g.setColor(Palette.alpha(Palette.gold, 120));
                g.fillRect(0, 0, getWidth(), 1);
            }
        };
        line.setPreferredSize(new Dimension(10, 2));
        panel.add(line, java.awt.BorderLayout.SOUTH);
        panel.setBorder(BorderFactory.createEmptyBorder(0, 0, 6, 0));
        return panel;
    }

    // ------------------------------------------------------------------ badges

    /** A small rounded "pill" label. */
    public static JLabel badge(String text, Color background, Color foreground) {
        JLabel label = new JLabel(text) {
            @Override
            protected void paintComponent(Graphics g0) {
                Graphics2D g = (Graphics2D) g0.create();
                g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
                g.setColor(getBackground());
                g.fill(new RoundRectangle2D.Float(0, 0, getWidth(), getHeight(), 6, 6));
                g.dispose();
                super.paintComponent(g0);
            }
        };
        label.setOpaque(false);
        label.setBackground(background);
        label.setForeground(foreground);
        label.setFont(Palette.sans(Font.BOLD, 11));
        label.setBorder(BorderFactory.createEmptyBorder(3, 8, 3, 8));
        return label;
    }

    public static JLabel difficultyBadge(Difficulty difficulty) {
        switch (difficulty) {
            case EASY:
                return badge("EASY", new Color(111, 176, 122, 64), new Color(0x9ED6A6));
            case MEDIUM:
                return badge("MEDIUM", new Color(224, 168, 74, 64), new Color(0xF0C47A));
            default:
                return badge("HARD", new Color(210, 90, 90, 72), new Color(0xF08A8A));
        }
    }

    public static JLabel statusBadge(CaseStatus status) {
        switch (status) {
            case SOLVED:
                return badge("SOLVED", new Color(111, 176, 122, 64), new Color(0x9ED6A6));
            case LOCKED:
                return badge("LOCKED", new Color(154, 166, 178, 50), new Color(0xC0C8D0));
            default:
                return badge("UNLOCKED", Palette.alpha(Palette.gold, 42), Palette.gold);
        }
    }

    // ------------------------------------------------------------------ images

    /**
     * Scales and centre-crops a picture so that it exactly fills {@code width x height}
     * (the same "cover" behaviour as CSS). Results are cached.
     */
    public static synchronized BufferedImage cover(BufferedImage source, int width, int height) {
        Map<String, BufferedImage> perImage = COVER_CACHE.computeIfAbsent(source, k -> new java.util.HashMap<>());
        String key = width + "x" + height;
        BufferedImage cached = perImage.get(key);
        if (cached != null) {
            return cached;
        }
        double iw = source.getWidth();
        double ih = source.getHeight();
        double target = (double) width / height;
        int cw;
        int ch;
        if (iw / ih > target) {
            ch = (int) ih;
            cw = (int) Math.round(ih * target);
        } else {
            cw = (int) iw;
            ch = (int) Math.round(iw / target);
        }
        int x = (int) ((iw - cw) / 2);
        int y = (int) ((ih - ch) / 2);
        BufferedImage result = scale(source.getSubimage(x, y, cw, ch), width, height);
        perImage.put(key, result);
        return result;
    }

    /** High-quality scaling: large reductions are done in several halving steps. */
    public static BufferedImage scale(BufferedImage source, int width, int height) {
        BufferedImage current = source;
        int cw = current.getWidth();
        int ch = current.getHeight();
        while (cw / 2 >= width && ch / 2 >= height) {
            cw /= 2;
            ch /= 2;
            current = draw(current, cw, ch);
        }
        return draw(current, width, height);
    }

    private static BufferedImage draw(BufferedImage source, int width, int height) {
        BufferedImage out = new BufferedImage(Math.max(1, width), Math.max(1, height), BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = out.createGraphics();
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BICUBIC);
        g.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
        g.drawImage(source, 0, 0, width, height, null);
        g.dispose();
        return out;
    }

    /** A darkened black-and-white copy (used for locked cases). */
    public static BufferedImage greyscale(BufferedImage source) {
        BufferedImage out = new BufferedImage(source.getWidth(), source.getHeight(), BufferedImage.TYPE_INT_ARGB);
        for (int y = 0; y < source.getHeight(); y++) {
            for (int x = 0; x < source.getWidth(); x++) {
                int argb = source.getRGB(x, y);
                int a = argb >>> 24;
                int r = (argb >> 16) & 0xFF;
                int gr = (argb >> 8) & 0xFF;
                int b = argb & 0xFF;
                int lum = (int) ((0.30 * r + 0.59 * gr + 0.11 * b) * 0.62);
                out.setRGB(x, y, (a << 24) | (lum << 16) | (lum << 8) | lum);
            }
        }
        return out;
    }

    // ------------------------------------------------------------------ progress bar

    /** A thin gold progress bar with a value between 0.0 and 1.0. */
    public static class Meter extends JComponent {
        private double value;
        private Color fillColour;

        public Meter(int width, int height) {
            setPreferredSize(new Dimension(width, height));
            setMinimumSize(new Dimension(width, height));
            setOpaque(false);
        }

        private final Timer shimmer = new Timer(40, e -> repaint());

        @Override
        public void addNotify() {
            super.addNotify();
            shimmer.start();
        }

        @Override
        public void removeNotify() {
            shimmer.stop();
            super.removeNotify();
        }

        public void setValue(double value) {
            this.value = Math.max(0, Math.min(1, value));
            repaint();
        }

        public Meter withColour(Color colour) {
            this.fillColour = colour;
            return this;
        }

        @Override
        protected void paintComponent(Graphics g0) {
            Graphics2D g = (Graphics2D) g0.create();
            g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
            int w = getWidth();
            int h = getHeight();
            g.setColor(new Color(255, 255, 255, 28));
            g.fill(new RoundRectangle2D.Float(0, 0, w, h, h, h));
            int fill = (int) Math.round(w * value);
            if (fill > 0) {
                Color base = fillColour != null ? fillColour : Palette.gold;
                g.setPaint(new GradientPaint(0, 0, base, w, 0, fillColour != null ? base.brighter() : Palette.goldWarm));
                RoundRectangle2D bar = new RoundRectangle2D.Float(0, 0, Math.max(fill, h), h, h, h);
                g.fill(bar);
                // moving highlight inside the bar
                java.awt.Shape oldClip = g.getClip();
                g.clip(bar);
                double sx = ((Fx.seconds() * 0.7) % 1.0) * (Math.max(fill, h) + 60) - 40;
                g.setPaint(new java.awt.LinearGradientPaint((float) sx, 0, (float) sx + 40, 0,
                        new float[]{0f, 0.5f, 1f}, new Color[]{new Color(255, 255, 255, 0),
                        new Color(255, 255, 255, 120), new Color(255, 255, 255, 0)}));
                g.fillRect((int) sx, 0, 40, h);
                g.setClip(oldClip);
            }
            g.setColor(Palette.alpha(Palette.goldWarm, 120));
            g.setStroke(new BasicStroke(1f));
            g.draw(new RoundRectangle2D.Float(0.5f, 0.5f, w - 1f, h - 1f, h, h));
            g.dispose();
        }
    }

    // ------------------------------------------------------------------ animation

    /**
     * Reveals {@code full} gradually (typewriter effect).
     *
     * @return the running timer, so the caller can stop it if the screen is left
     */
    public static Timer typewriter(Consumer<String> setter, String full, int charsPerTick, Runnable whenDone) {
        final int[] shown = {0};
        Timer timer = new Timer(22, null);
        timer.addActionListener(e -> {
            shown[0] = Math.min(full.length(), shown[0] + charsPerTick);
            setter.accept(full.substring(0, shown[0]));
            if (shown[0] >= full.length()) {
                timer.stop();
                if (whenDone != null) {
                    whenDone.run();
                }
            }
        });
        setter.accept("");
        timer.start();
        return timer;
    }
}

// ======================================================================
// ui/VerdictScreen.java
// ======================================================================
/**
 * VerdictScreen - the final accusation: pick one suspect and at least two pieces of supporting
 * evidence. The rules (a suspect must be chosen, enough evidence, attempts left) are checked by
 * the service, which throws a game exception with a friendly message when they are not met.
 */
class VerdictScreen extends JPanel implements ScreenController {

    private final InvestigationService session = GameContext.get().getSession().orElse(null);
    private final InvestigationHeader header = new InvestigationHeader(Screen.VERDICT);
    private final JPanel suspectRow = Ui.transparent(new FlowLayout(FlowLayout.CENTER, 26, 0));
    private final JPanel evidenceRow = Ui.transparent(new FlowLayout(FlowLayout.LEFT, 12, 8));
    private final JLabel evidenceCount = Ui.label("0 selected", Palette.sans(Font.BOLD, 13), Palette.gold);
    private final JLabel summaryLabel = Ui.label("", Palette.sans(Font.BOLD, 18), Palette.gold);
    private final JLabel attemptsLabel = Ui.label("", Palette.sans(Font.PLAIN, 13), Palette.MUTED);
    private final GameButton submit = new GameButton("SUBMIT VERDICT", GameButton.Style.PRIMARY);
    private final List<SuspectCard> suspectCards = new ArrayList<>();
    private final Set<String> selectedEvidence = new LinkedHashSet<>();
    private String selectedSuspect;

    /** A clickable suspect card with a radio indicator. */
    private final class SuspectCard extends Card {
        private final Suspect suspect;
        private boolean chosen;

        private SuspectCard(Suspect suspect) {
            super(null);
            this.suspect = suspect;
            withPadding(14, 14, 16, 14).withFill(Palette.alpha(Palette.NAVY, 230));
            setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
            JComponent radio = new JComponent() {
                @Override
                protected void paintComponent(Graphics g0) {
                    Graphics2D g = (Graphics2D) g0.create();
                    g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
                    g.setColor(Palette.gold);
                    g.setStroke(new java.awt.BasicStroke(2.5f));
                    g.drawOval(2, 2, 20, 20);
                    if (chosen) {
                        g.fillOval(7, 7, 10, 10);
                    }
                    g.dispose();
                }
            };
            radio.setPreferredSize(new Dimension(24, 24));
            radio.setMaximumSize(new Dimension(24, 24));
            add(centre(radio));
            add(Box.createVerticalStrut(10));
            add(centre(new ImageFrame(suspect.getPortraitPath(), 140, 160, 5, true, false)));
            add(Box.createVerticalStrut(10));
            add(centre(Ui.label(suspect.getName().toUpperCase(), Palette.serif(Font.BOLD, 17), Palette.gold)));
            add(Box.createVerticalStrut(4));
            add(centre(Ui.muted(suspect.getOccupation())));
            setPreferredSize(new Dimension(220, 292));
            setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
            addMouseListener(new MouseAdapter() {
                @Override
                public void mouseClicked(MouseEvent e) {
                    AudioManager.get().play(AudioManager.Sfx.CLICK);
                    selectSuspect(suspect.getId());
                }
            });
        }

        private void setChosen(boolean chosen) {
            this.chosen = chosen;
            withFill(chosen ? Palette.alpha(Palette.gold, 38) : Palette.alpha(Palette.NAVY, 230));
            withOutline(chosen ? Palette.gold : Palette.alpha(Palette.gold, 140));
            repaint();
        }

        private JComponent centre(JComponent c) {
            c.setAlignmentX(Component.CENTER_ALIGNMENT);
            return c;
        }
    }

    public VerdictScreen() {
        super(new BorderLayout());
        setOpaque(true);
        setBackground(Palette.BLACK);
        if (session == null) {
            SwingUtilities.invokeLater(() -> Navigator.goTo(Screen.MAIN_MENU));
            return;
        }
        add(header, BorderLayout.NORTH);

        JLabel title = Ui.title("SELECT THE CULPRIT", 36);
        JLabel subtitle = Ui.muted("Accuse one suspect and support the accusation with at least two pieces of evidence that prove their guilt.");
        JPanel titleBox = Ui.transparent(new BorderLayout(0, 6));
        title.setHorizontalAlignment(JLabel.CENTER);
        subtitle.setHorizontalAlignment(JLabel.CENTER);
        titleBox.add(title, BorderLayout.NORTH);
        titleBox.add(subtitle, BorderLayout.CENTER);

        for (Suspect suspect : session.getCrimeCase().getSuspects()) {
            SuspectCard card = new SuspectCard(suspect);
            suspectCards.add(card);
            suspectRow.add(card);
        }

        Card evidenceCard = new Card(new BorderLayout(0, 8)).withPadding(14, 18, 14, 18);
        JPanel evidenceHead = Ui.transparent(new BorderLayout());
        JPanel evidenceTitle = Ui.row(10, Ui.label("SUPPORTING EVIDENCE", Palette.serif(Font.BOLD, 17), Palette.gold),
                Ui.muted("(select at least 2)"));
        evidenceHead.add(evidenceTitle, BorderLayout.WEST);
        evidenceHead.add(evidenceCount, BorderLayout.EAST);
        evidenceCard.add(evidenceHead, BorderLayout.NORTH);
        evidenceCard.add(evidenceRow, BorderLayout.CENTER);
        evidenceCard.setMaximumSize(new Dimension(1100, 400));

        submit.addActionListener(e -> onSubmit());
        JPanel summaryText = Ui.column(4, summaryLabel, attemptsLabel);
        JPanel bottom = Ui.transparent(new BorderLayout());
        bottom.add(summaryText, BorderLayout.WEST);
        bottom.add(submit, BorderLayout.EAST);
        bottom.setMaximumSize(new Dimension(1100, 80));

        JPanel column = Ui.transparent(null);
        column.setLayout(new BoxLayout(column, BoxLayout.Y_AXIS));
        for (JComponent c : new JComponent[]{titleBox, suspectRow, evidenceCard, bottom}) {
            c.setAlignmentX(Component.CENTER_ALIGNMENT);
        }
        column.add(titleBox);
        column.add(Box.createVerticalStrut(14));
        column.add(suspectRow);
        column.add(Box.createVerticalStrut(14));
        column.add(evidenceCard);
        column.add(Box.createVerticalStrut(12));
        column.add(bottom);
        column.setBorder(BorderFactory.createEmptyBorder(6, 24, 12, 24));

        JPanel centred = Ui.transparent(new java.awt.GridBagLayout());
        centred.add(column);
        JScrollPane scroll = new JScrollPane(centred, ScrollPaneConstants.VERTICAL_SCROLLBAR_AS_NEEDED,
                ScrollPaneConstants.HORIZONTAL_SCROLLBAR_AS_NEEDED);
        scroll.setOpaque(false);
        scroll.getViewport().setOpaque(false);
        scroll.setBorder(null);
        scroll.getVerticalScrollBar().setUnitIncrement(18);
        add(scroll, BorderLayout.CENTER);

        buildEvidence();
        updateSummary();
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        java.awt.image.BufferedImage image = ResourceLoader.image("/images/backgrounds/office_blur.jpg");
        Graphics2D g = (Graphics2D) g0.create();
        g.drawImage(Ui.cover(image, Math.max(1, getWidth()), Math.max(1, getHeight())), 0, 0, null);
        g.setColor(new Color(5, 8, 12, 205));
        g.fillRect(0, 0, getWidth(), getHeight());
        g.dispose();
    }

    private void selectSuspect(String suspectId) {
        selectedSuspect = suspectId;
        for (SuspectCard card : suspectCards) {
            card.setChosen(card.suspect.getId().equals(suspectId));
        }
        updateSummary();
    }

    private void buildEvidence() {
        evidenceRow.removeAll();
        if (session.getState().getCollectedEvidence().isEmpty()) {
            evidenceRow.add(Ui.muted("Your inventory is empty. Search the crime scene first."));
            return;
        }
        for (String id : session.getState().getCollectedEvidence()) {
            Evidence evidence = session.getCrimeCase().findEvidence(id).orElse(null);
            if (evidence == null) {
                continue;
            }
            GameButton chip = new GameButton(Ui.html(evidence.getName(), 120).replace("<td>", "<td align='center'>"), GameButton.Style.CHIP);
            chip.setIcon(new ImageIcon(Ui.cover(ResourceLoader.image(evidence.getImagePath()), 120, 80)));
            chip.setIconTextGap(6);
            chip.setPreferredSize(new Dimension(150, 130));
            chip.addActionListener(e -> {
                if (selectedEvidence.remove(id)) {
                    chip.setActive(false);
                } else {
                    selectedEvidence.add(id);
                    chip.setActive(true);
                }
                updateSummary();
            });
            evidenceRow.add(chip);
        }
    }

    private void updateSummary() {
        summaryLabel.setText((selectedSuspect == null ? "No suspect selected"
                : "Accused: " + session.getCrimeCase().displayNameOf(selectedSuspect))
                + "   |   Evidence presented: " + selectedEvidence.size());
        evidenceCount.setText(selectedEvidence.size() + " selected");
        attemptsLabel.setText("Accusations remaining: " + session.getAttemptsRemaining()
                + "   (a wrong accusation costs " + ScoreCalculator.WRONG_ACCUSATION_PENALTY + " points)");
    }

    private void onSubmit() {
        try {
            Suspect accused = session.validateVerdict(selectedSuspect, selectedEvidence);
            boolean sure = Dialogs.confirm("Submit final verdict?",
                    "You are accusing " + accused.getName() + " with " + selectedEvidence.size()
                            + " piece(s) of supporting evidence.\n\nA wrong accusation costs "
                            + ScoreCalculator.WRONG_ACCUSATION_PENALTY + " points and one of your "
                            + session.getAttemptsRemaining() + " remaining attempt(s).", "Accuse " + accused.getName());
            if (!sure) {
                return;
            }
            VerdictResult result = session.submitVerdict(selectedSuspect, selectedEvidence);
            GameContext.get().recordVerdict(result);
            Navigator.goTo(result.isSolved() ? Screen.CASE_SOLVED : Screen.CASE_FAILED);
        } catch (GameException e) {
            Dialogs.gameError(e);
        } catch (IOException e) {
            Dialogs.unexpected("The verdict could not be saved", e);
        }
    }
}


// ======================================================================
//  Assets - finds the images, sounds and case files in the "assets" folder
// ======================================================================
final class Assets {
    private static java.nio.file.Path root;

    private Assets() {
    }

    /** @return the project folder: the folder that contains "assets" (data/ is created next to it) */
    static synchronized java.nio.file.Path root() {
        if (root == null) {
            java.util.List<java.nio.file.Path> candidates = new java.util.ArrayList<>();
            java.nio.file.Path cwd = java.nio.file.Paths.get(System.getProperty("user.dir")).toAbsolutePath();
            candidates.add(cwd);
            if (cwd.getParent() != null) {
                candidates.add(cwd.getParent());
            }
            try {
                java.nio.file.Path code = java.nio.file.Paths.get(
                        Assets.class.getProtectionDomain().getCodeSource().getLocation().toURI());
                java.nio.file.Path dir = java.nio.file.Files.isDirectory(code) ? code : code.getParent();
                for (int i = 0; dir != null && i < 3; i++, dir = dir.getParent()) {
                    candidates.add(dir);
                }
            } catch (Exception ignored) {
                // use the working directory
            }
            root = cwd;
            for (java.nio.file.Path p : candidates) {
                if (java.nio.file.Files.isDirectory(p.resolve("assets").resolve("images"))) {
                    root = p;
                    break;
                }
            }
        }
        return root;
    }

    /** @param path a path such as "/images/cases/case01.png"; @return its URL, or null if missing */
    static java.net.URL url(String path) {
        if (path == null) {
            return null;
        }
        String rel = path.startsWith("/") ? path.substring(1) : path;
        java.net.URL onClasspath = Assets.class.getResource("/" + rel);
        if (onClasspath != null) {
            return onClasspath;
        }
        java.nio.file.Path file = root().resolve("assets").resolve(rel);
        try {
            return java.nio.file.Files.isRegularFile(file) ? file.toUri().toURL() : null;
        } catch (java.net.MalformedURLException e) {
            return null;
        }
    }

    static java.io.InputStream stream(String path) {
        java.net.URL url = url(path);
        try {
            return url == null ? null : url.openStream();
        } catch (java.io.IOException e) {
            return null;
        }
    }
}

