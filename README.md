```
import 'dart:async';
import 'dart:developer';
import 'dart:io';
import 'dart:ui';

import 'package:cached_network_image/cached_network_image.dart';
import 'package:dappunk_app/bloc_channels/bloc/channel_bloc.dart';
import 'package:dappunk_app/bloc_channels/controllers/channel_popup_controller.dart';
import 'package:dappunk_app/bloc_channels/models/channel_message_model.dart';
import 'package:dappunk_app/bloc_channels/service/channel_video_pool.dart';
import 'package:dappunk_app/bloc_channels/views/widgets/popups/bloc_channel_list_popup.dart';
import 'package:dappunk_app/bloc_channels/views/widgets/sliding_preview_banner.dart';
import 'package:dappunk_app/blocmessenger/models/chat_message_model.dart'
    as chat_msg_model;
import 'package:dappunk_app/blocmessenger/views/widgets/countdown_timer.dart';
import 'package:dappunk_app/blocmessenger/views/widgets/expiry_title.dart';
import 'package:dappunk_app/blocmessenger/views/widgets/others_buyers_list.dart';
import 'package:dappunk_app/blocmessenger/views/widgets/own_buyers_list_popup.dart';
import 'package:dappunk_app/common/models/custom_video_player_models.dart';
import 'package:dappunk_app/common/models/media_models.dart';
import 'package:dappunk_app/common/views/widgets/app_toast.dart';
import 'package:dappunk_app/common/views/widgets/buttons/update_button.dart';
import 'package:dappunk_app/common/views/widgets/card_details/enitre_card_widget.dart';
import 'package:dappunk_app/common/views/widgets/card_details/purchase_history_card.dart';
import 'package:dappunk_app/common/views/widgets/custom_video_player.dart';
import 'package:dappunk_app/common/views/widgets/dp_popup.dart';
import 'package:dappunk_app/common/views/widgets/full_screen_swipe.dart';
import 'package:dappunk_app/common/views/widgets/open_popup.dart';
import 'package:dappunk_app/common/views/widgets/popup_button.dart';
import 'package:dappunk_app/common/views/widgets/popups/verify_email_popup.dart';
import 'package:dappunk_app/common/views/widgets/reusable_widget/svg_component.dart';
import 'package:dappunk_app/common/views/widgets/video_processing_info_banner.dart';
import 'package:dappunk_app/common/views/widgets/video_processing_overlay.dart';
import 'package:dappunk_app/discovery/model/discovery_model.dart'
    hide Pixelated;
import 'package:dappunk_app/localization/constant/translate_constant.dart';
import 'package:dappunk_app/payment/controller/payment_controller.dart';
import 'package:dappunk_app/payment/views/payment_status_popup.dart';
import 'package:dappunk_app/settings/controller/download_controller.dart';
import 'package:dappunk_app/settings/repos/download_repo.dart';
import 'package:dappunk_app/user/controller/theme_controller.dart';
import 'package:dappunk_app/user/controller/user_controller.dart';
import 'package:dappunk_app/user/views/profile/widgets/hide_owned_item.dart';
import 'package:dappunk_app/utils/api/dio_service.dart';
import 'package:dappunk_app/utils/constants/app_assets.dart';
import 'package:dappunk_app/utils/constants/app_dimensions.dart';
import 'package:dappunk_app/utils/constants/ui_constants.dart';
import 'package:dappunk_app/utils/download_queue/provider/download_queue_controller.dart';
import 'package:dappunk_app/utils/helper/web3_helper.dart';
import 'package:dappunk_app/utils/routes/app_route_names.dart';
import 'package:dappunk_app/utils/services/cookie_service/video_cookie_service.dart';
import 'package:dappunk_app/utils/services/video_processing_service.dart';
import 'package:dappunk_app/utils/theme/colors.dart';
import 'package:dappunk_app/utils/wallet_connect/utils/constants/app_constants.dart';
import 'package:dappunk_app/widgets/dp_cash_network.dart';
import 'package:dappunk_app/widgets/thumbnail_to_original_fade_image.dart';
import 'package:flutter/foundation.dart';
import 'package:flutter/material.dart';
import 'package:flutter_svg/svg.dart';
import 'package:go_router/go_router.dart';
import 'package:provider/provider.dart';
import 'package:video_player/video_player.dart';

enum _ImageRenderMode { stealth, soldOut, owned, active, expired }

enum _ImageRenderer { offlineFile, preloadedFile, fadeThumbnail, cachedNetwork }

class ChannelPopupCard extends StatefulWidget {
  final bool? isChatContent;
  final String? itemId;
  final String? itemName;
  final String? userId;
  final String? currentUserId;
  final String mediaUrl;
  final bool isLoading;
  final String? price;
  final int remQty;
  final int qty;
  final double fileSize;
  final int width;
  final int height;
  final String username;
  final String dateCreated;
  final bool isStealth;
  final bool isPixelated;
  final bool isVideo;
  final bool? premiumPost;
  final bool isCreated;
  final bool isOwned;
  final double royalties;
  final String title;
  final String description;
  final MediaTypeEnum mediaTypeEnum;
  final String? offlineFileName;
  final String itemType;
  final bool? isDiscovery;
  final bool? isChannel;
  final DiscoveryModel? discoveryModel;
  final ChannelMessageModel? channelMessageModel;
  final VideoPlayerController? videoController;
  final String? timeFromChat;
  final bool displayQuantity;
  final bool isShadow;
  final bool? fromChannels;
  final bool nonPixelatedTile;
  final bool isItemExpired;
  final bool? isPrivate;
  final bool? fromOwnedItems;
  final int? ownedQuantity;
  final bool? isOwnChannel;
  final bool? isChat;
  final bool? isSender;
  final bool? isDeleted;
  final bool? isSale;
  final bool? isPurchaseHistory;
  final bool? isFromProfile;
  final bool? isFromOtherUserProfile;
  final Function(FullScreenResult)? onFullScreenResult;
  final bool? isMuted;
  final Function(bool)? onMuteStateChanged;
  final Function(bool)? onVideoSliderActive;
  final bool? isFromPurchaseHistory;
  final bool? onOpenContentDetails;
  final String? usagePermissionUntil;
  final String? disclaimer;
  final bool? isCreatedByOwner;
  final VoidCallback? onDeclineContentPurchase;
  final VoidCallback? handleDeclineContentPurchase;
  final bool? isFromDownload;
  final String? thumbnailUrl;
  final File? preloadedImageFile;
  final String? invokedOn;
  final bool isGroup;
  final Pixelated? pixelatedOriginal;
  final bool? isPixelatedCardSlide;
  final bool? showIndicator;
  final Function(bool)? hidePageIndicatorDots;
  final bool isFromSwipeableDiscoveryView;
  final bool
  hideBottomSection; // Hide price and button section when inside swipeable view
  final String? resellItemId;
  final String? channelId;
  final String? channelMessageId;
  final String? messageId;
  final String? chatId;
  final DownloadItem? downloadItem;
  final chat_msg_model.ChatMessageModel? chatMessage;
  final bool isTemporaryMessage;
  final bool? fromImageTile;

  const ChannelPopupCard({
    super.key,
    this.fromImageTile = false,
    this.showIndicator = true,
    this.pixelatedOriginal,
    this.isChatContent = false,
    this.itemId,
    this.itemName,
    this.isSale = false,
    this.isPurchaseHistory = false,
    this.nonPixelatedTile = false,
    required this.mediaUrl,
    required this.fileSize,
    this.isLoading = false,
    required this.width,
    required this.height,
    required this.username,
    required this.isStealth,
    required this.isPixelated,
    required this.royalties,
    required this.title,
    required this.description,
    required this.dateCreated,
    required this.mediaTypeEnum,
    required this.isCreated,
    required this.isOwned,
    this.offlineFileName,
    this.itemType = "regular",
    this.price,
    this.remQty = 0,
    this.qty = 1,
    this.userId,
    this.currentUserId,
    this.isDiscovery = true,
    this.premiumPost,
    this.discoveryModel,
    this.isChannel = false,
    this.videoController,
    required this.isVideo,
    this.channelMessageModel,
    this.timeFromChat,
    this.displayQuantity = true,
    this.isShadow = false,
    this.isItemExpired = false,
    this.fromChannels = false,
    this.isPrivate = false,
    this.fromOwnedItems = false,
    this.ownedQuantity,
    this.isOwnChannel = false,
    this.isChat = false,
    this.isSender = false,
    this.isDeleted = false,
    this.isFromProfile = false,
    this.isFromOtherUserProfile = false,
    this.onFullScreenResult,
    this.isMuted,
    this.onMuteStateChanged,
    this.onVideoSliderActive,
    this.isFromPurchaseHistory = false,
    this.onOpenContentDetails = false,
    this.usagePermissionUntil,
    this.disclaimer,
    this.isCreatedByOwner,
    this.onDeclineContentPurchase,
    this.handleDeclineContentPurchase,
    this.isFromDownload = false,
    this.thumbnailUrl,
    this.preloadedImageFile,
    this.invokedOn,
    this.isGroup = false,
    this.isPixelatedCardSlide = false,
    this.hidePageIndicatorDots,
    this.isFromSwipeableDiscoveryView = false,
    this.hideBottomSection = false,
    this.resellItemId,
    this.channelId,
    this.channelMessageId,
    this.messageId,
    this.chatId,
    this.downloadItem,
    this.chatMessage,
    this.isTemporaryMessage = false,
  });

  @override
  State<ChannelPopupCard> createState() => _ChannelPopupCardState();
}

class _ChannelPopupCardState extends State<ChannelPopupCard>
    with TickerProviderStateMixin {
  Timer? _timer;
  String time = "";
  bool isItemExpired = false;
  bool isImageExpanded = true;
  bool? isVideoItem;
  late AnimationController _animationController;
  late Animation<Offset> _slideAnimation;
  late Animation<Offset> _expandIconSlideAnimation;

  final ScrollController _scrollController = ScrollController();
  bool _showTopFade = false;
  bool _showBottomFade = true;
  late TransformationController _transformationController;
  bool _showBackButton = true; // Track back button visibility based on scroll

  OverlayEntry? _overlayEntry;
  OverlayEntry? _downloadOverlayEntry;
  bool _isDownloading = false;
  double _downloadProgress = 0.0;
  late AnimationController _zoomAnimationController;
  final Matrix4Tween _zoomTween = Matrix4Tween(
    begin: Matrix4.identity(),
    end: Matrix4.identity(),
  );

  int _pointerCount = 0;
  bool _isZoomed = false;

  Map<String, String> headers = {};
  int _headersFetchTimestamp = 0;
  bool _headersLoaded = false;
  final double _initialScale = 1.15;
  bool _initialFitApplied = false;
  double _fitScale = 1.0;
  BoxFit _initialBoxFit = BoxFit.contain;
  bool? _offlineFileExists;
  bool? _preloadedFileExists;
  int _headersRetryCount = 0;
  bool _processingBlock = false;
  Future<void>? _shouldBlockEvalFuture;
  VideoPlayerController? _channelPoolController;
  String? _pooledUrl;

  @override
  void initState() {
    super.initState();
    print("[DISCOVERY FLOW]: Channel popup ENTRY");
    _transformationController = TransformationController();
    _transformationController.value = Matrix4.identity();
    _maybeAcquireChannelController();

    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (!mounted) return;
      final renderBox = context.findRenderObject() as RenderBox?;
      if (renderBox == null) return;
      final size = renderBox.size;
      final _contentFill = finalContentFill;

      final double scale = _contentFill == "BoxFit.cover"
          ? _initialScale
          : widget.isShadow
          ? 1.3
          : 1.0;
      final dx = (size.width - size.width * scale) / 2;
      final dy = (size.height - size.height * scale) / 2;
      _transformationController.value = Matrix4.identity()
        ..translate(dx, dy)
        ..scale(scale);
    });

    _checkOfflineFileExists();
    _checkPreloadedFileExists();
    _loadHeaders();
    _animationController = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 200),
    );

    _zoomAnimationController =
        AnimationController(
          vsync: this,
          duration: const Duration(milliseconds: 200),
        )..addListener(() {
          _transformationController.value = _zoomTween.transform(
            _zoomAnimationController.value,
          );
        });

    isItemExpired = widget.isItemExpired;
    isImageExpanded = true;
    isVideoItem = widget.isVideo;
    time = "";

    print("[ChannelPopupCard] initState:");
    print("  widget.isItemExpired: ${widget.isItemExpired}");
    print("  widget.itemType: ${widget.itemType}");
    print("  widget.fromImageTile: ${widget.fromImageTile}");
    print(
      "  widget.channelMessageModel != null: ${widget.channelMessageModel != null}",
    );
    print(
      "  widget.channelMessageModel?.item?.saleEndTime: ${widget.channelMessageModel?.item?.saleEndTime}",
    );

    if (isItemExpired) {
      time = DateTime.now().toIso8601String();
      print("  Item is expired, time set to: $time");
    } else {
      if (widget.timeFromChat != null) {
        time = widget.timeFromChat ?? "";
      }
      if (widget.timeFromChat == null &&
          (widget.discoveryModel?.saleEndTime != null ||
              widget.channelMessageModel?.item?.saleEndTime != null)) {
        print("  Calling getTimerValues() to calculate expiry...");
        getTimerValues();
        _startTimer();
        print("  After getTimerValues(), isItemExpired: $isItemExpired");
      }
    }

    _slideAnimation = Tween<Offset>(begin: const Offset(0, 1), end: Offset.zero)
        .animate(
          CurvedAnimation(
            parent: _animationController,
            curve: Curves.decelerate,
          ),
        );

    _scrollController.addListener(_handleScroll);

    itemStateDetailsIndex = getItemStateDetails();

    _expandIconSlideAnimation =
        Tween<Offset>(begin: const Offset(0, 1), end: Offset.zero).animate(
          CurvedAnimation(
            parent: _animationController,
            curve: Curves.decelerate,
          ),
        );
  }

  @override
  void dispose() {
    print("[DISCOVERY FLOW]: Channel popup EXIT");
    _allowInteractionNotifier.dispose();
    _zoomAnimationController.dispose();
    _animationController.dispose();
    _timer?.cancel();
    _scrollController.dispose();
    _downloadOverlayEntry?.remove();
    if (widget.videoController != null) {
      widget.videoController!.pause();
    }
    if (_pooledUrl != null) {
      ChannelVideoPool.instance.release(_pooledUrl!);
    }
    _transformationController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final themeProvider = Provider.of<ThemeController>(context, listen: false);
    final paymentController = Provider.of<PaymentController>(
      context,
      listen: false,
    );
    final userController = Provider.of<UserController>(context, listen: false);

    final popupController = Provider.of<ChannelPopupController>(context);

    if (widget.onOpenContentDetails == true &&
        !popupController.isAnyPopupVisible) {
      WidgetsBinding.instance.addPostFrameCallback((_) {
        if (!popupController.isDisposed) {
          popupController.showInfo();
        }
      });
    }

    // Reset back button visibility when buy now popup is closed
    if (!popupController.isBuyNowVisible && !_showBackButton) {
      WidgetsBinding.instance.addPostFrameCallback((_) {
        if (mounted) {
          setState(() {
            _showBackButton = true;
          });
        }
      });
    }

    final userData = userController.userData;
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        DpPopup(
          borderRadius: 20,
          isTransparent: true,
          child: ClipRRect(
            borderRadius: BorderRadius.circular(20.0),
            child:
                popupController.isInfoVisible ||
                    popupController.isBuyerListVisible ||
                    popupController.isPurchaseHistoryVisible ||
                    popupController.isBuyNowVisible ||
                    popupController.isChannelListVisible
                //CONTENT CARD - Back
                ? _contentCardBackDetails(context, popupController)
                //CONTENT CARD - Front
                : _contentCardFrontMedia(
                    context,
                    popupController,
                    themeProvider,
                  ),
          ),
        ),
        // Only show bottom sections if hideBottomSection is false
        if (!widget.hideBottomSection) ...[
          (widget.isFromDownload ?? false)
              ? Container(
                  margin: EdgeInsets.only(top: 5, right: 10),
                  height: 40,
                  child: Material(
                    color: Colors.transparent,
                    child: Row(
                      mainAxisAlignment: MainAxisAlignment.end,
                      children: [
                        DpDarkRoundedButton(
                          color:
                              (widget.premiumPost != null &&
                                  widget.premiumPost == true)
                              ? AppColors.dappunkPurple
                              : null,
                          title: "Export",
                          icon: "assets/icons/svg/export.svg",
                          isTrailingIcon: true,
                          onTap: () async {
                            if (widget.downloadItem == null) {
                              return;
                            }
                            final DownloadItem itemToExport =
                                widget.downloadItem!;

                            try {
                              // 2. Call the function from the repo
                              bool success = await DownloadRepo()
                                  .exportFileToGallery(itemToExport);

                              // 3. Show feedback (IMPORTANT: check 'mounted' in async calls)
                              if (mounted) {
                                toast(
                                  context,
                                  success
                                      ? "File exported to gallery."
                                      : "Export failed. Please try again.",
                                );
                                // ScaffoldMessenger.of(context).showSnackBar(
                                //   SnackBar(
                                //     content: Text(success
                                //         ? "File exported to gallery!"
                                //         : "Export failed. Please try again."),
                                //     backgroundColor:
                                //         success ? Colors.green : Colors.red,
                                //   ),
                                // );
                              }
                            } catch (e) {
                              debugPrint("Error exporting file: $e");
                              if (mounted) {
                                ScaffoldMessenger.of(context).showSnackBar(
                                  const SnackBar(
                                    content: Text(
                                      "An error occurred during export.",
                                    ),
                                    backgroundColor: Colors.red,
                                  ),
                                );
                              }
                            }
                          },
                        ),
                      ],
                    ),
                  ),
                )
              : SizedBox(),
          widget.isShadow
              ? GestureDetector(
                  onTap: () {
                    Navigator.of(context).pop();
                  },
                  child: Container(color: Colors.transparent, height: 49),
                )
              : (widget.itemType != "attachment")
              ? Padding(
                  padding: const EdgeInsets.only(
                    left: 15.0,
                    right: 10.0,
                    top: 11.5,
                  ),
                  child: ClipRRect(
                    borderRadius: BorderRadius.circular(
                      UIConstants.mediumRadius,
                    ),
                    child: Material(
                      color: Colors.transparent,
                      child: Stack(
                        children: [
                          Positioned.fill(
                            child: GestureDetector(
                              onTap: () {
                                Navigator.of(context).pop();
                              },
                              child: Container(color: Colors.transparent),
                            ),
                          ),
                          widget.price != "OwnedByMe" &&
                                  widget.price != "OwnedByOthers"
                              ? Align(
                                  alignment: Alignment.topLeft,
                                  child: Text(
                                    (widget.isSale == true ||
                                            (widget.isPurchaseHistory == true &&
                                                widget.remQty == 0))
                                        ? ""
                                        : !isItemExpired || widget.isOwnChannel!
                                        ? "\$${_formatPrice(widget.price)}"
                                        : "",
                                    style: const TextStyle(
                                      fontSize: 25,
                                      fontWeight: FontWeight.w700,
                                      color: Colors.white,
                                    ),
                                  ),
                                )
                              : const SizedBox.shrink(),
                          if (widget.isSale == true ||
                              (widget.isPurchaseHistory == true &&
                                  widget.remQty == 0))
                            const Positioned(right: 0, child: SizedBox())
                          else
                            Positioned(
                              right: 0,
                              child: Row(
                                children: [
                                  if (widget.itemId != null &&
                                      paymentController.isLoading &&
                                      paymentController.currentItemId ==
                                          widget.itemId)
                                    const Padding(
                                      padding: EdgeInsets.only(
                                        right: 15.0,
                                        top: 5,
                                      ),
                                      child: SizedBox(
                                        width: 15,
                                        height: 15,
                                        child: CircularProgressIndicator(
                                          color: AppColors.mediumGrey,
                                          strokeWidth: 2.0,
                                        ),
                                      ),
                                    )
                                  else if (((widget.isDiscovery == true ||
                                              widget.isChannel!) &&
                                          widget.price != "OwnedByMe" &&
                                          widget.price != "OwnedByOthers" &&
                                          !widget.isStealth &&
                                          userController.currentUserId !=
                                              widget.userId &&
                                          widget.userId == null) ||
                                      (widget.isChat == true &&
                                          widget.isSender != null &&
                                          !widget.isSender!))
                                    DpDarkRoundedButton(
                                      color:
                                          (widget.premiumPost != null &&
                                              widget.premiumPost == true)
                                          ? AppColors.dappunkPurple
                                          : null,
                                      title: getTranslated(
                                        (isItemExpired &&
                                                !widget.isCreated &&
                                                userController.currentUserId !=
                                                    widget.userId)
                                            ? actionButtonText[3]
                                            : actionButtonText[itemStateDetailsIndex],
                                        context,
                                      )!,
                                      icon:
                                          (widget.premiumPost != null &&
                                              widget.premiumPost == true &&
                                              itemStateDetailsIndex == 2)
                                          ? actionButtonIcon[3]
                                          : actionButtonIcon[itemStateDetailsIndex] ==
                                                ""
                                          ? null
                                          : actionButtonIcon[itemStateDetailsIndex],
                                      isTrailingIcon: false,
                                      onTap: () {
                                        if (widget.hidePageIndicatorDots !=
                                                null &&
                                            widget.showIndicator != null) {
                                          widget.hidePageIndicatorDots!(false);
                                        }
                                        if (userData?.emailVerified == true) {
                                          int buttonIndex =
                                              itemStateDetailsIndex;

                                          if (isItemExpired &&
                                              !widget.isCreated &&
                                              userController.currentUserId !=
                                                  widget.userId) {
                                            buttonIndex = 3;
                                          }

                                          buttonIndex == 1
                                              ? popupController
                                                    .showPurchaseHistory()
                                              : buttonIndex == 0
                                              ? null
                                              : buttonIndex == 3
                                              ? popupController.showBuyerList()
                                              : (widget.isChat == true &&
                                                    widget.isSender != null &&
                                                    !widget.isSender!)
                                              ? onPayment(context)
                                              : _navigateToBuyNowScreen(
                                                  context,
                                                );
                                        } else {
                                          verifyEmailDialog(context);
                                        }
                                      },
                                    ),

                                  /* Comment out decline content purchase functionality
                                    if (widget.usagePermissionUntil != null &&
                                        widget.disclaimer != "" &&
                                        userController.currentUserId !=
                                            widget.userId)
                                      Padding(
                                        padding: const EdgeInsets.only(
                                          left: 10.0,
                                          right: 8.0,
                                        ),
                                        child: SizedBox(
                                          height: 27,
                                          width: 27,
                                          child: IconButton(
                                            style: IconButton.styleFrom(
                                              backgroundColor: AppColors.textDark,
                                              minimumSize: const Size(27, 27),
                                              padding: EdgeInsets.zero,
                                            ),
                                            onPressed: () {
                                              if (widget.isCreatedByOwner ==
                                                  true) {
                                                cancelContentSalePopup(context,
                                                    () {
                                                  Navigator.of(context).pop();
                                                  widget
                                                      .handleDeclineContentPurchase!();
                                                });
                                              } else {
                                                declineContentPurchasePopup(
                                                    context, () {
                                                  Navigator.of(context).pop();
                                                  widget
                                                      .onDeclineContentPurchase!();
                                                });
                                              }
                                            },
                                            icon: SvgPicture.asset(
                                              AppAssets.xCloseIcon,
                                              height: 22,
                                              width: 22,
                                              color: Colors.white,
                                            ),
                                          ),
                                        ),
                                      ),
                                    */
                                ],
                              ),
                            ),
                        ],
                      ),
                    ),
                  ),
                )
              : const SizedBox.shrink(),
        ], // End of conditional bottom sections
      ],
    );
  }

  int itemStateDetailsIndex = 0;

  int getItemStateDetails() {
    if (widget.isCreated) {
      return 1;
    } else if ((widget.isCreated && widget.remQty == widget.qty) ||
        isItemExpired) {
      return 1;
    } else if ((widget.remQty == 0 || isItemExpired) && !widget.isCreated) {
      return 1;
    } else {
      return 2;
    }
  }

  String _formatPrice(String? value) {
    final double v = double.tryParse(value ?? '') ?? 0.0;
    final absValue = v.abs();
    if (absValue % 1 == 0) {
      final whole = absValue.toInt().toString().replaceAllMapped(
        RegExp(r'(\d{1,3})(?=(\d{3})+(?!\d))'),
        (Match m) => '${m[1]},',
      );
      return whole;
    } else {
      final parts = absValue.toStringAsFixed(2).split('.');
      final wholePart = parts[0].replaceAllMapped(
        RegExp(r'(\d{1,3})(?=(\d{3})+(?!\d))'),
        (Match m) => '${m[1]},',
      );
      return '$wholePart.${parts[1]}';
    }
  }

  final List<String> actionButtonText = [
    "edit",
    "Purchase History",
    "buy_now",
    "buyers_list",
  ];
  final List<String> actionButtonIcon = [
    AppAssets.editIcon,
    "",
    AppAssets.priceTagIcon,
    "",
  ];

  void startDownloadWithProgress() {
    setState(() {
      _isDownloading = true;
      _downloadProgress = 0.0;
    });

    Timer.periodic(const Duration(milliseconds: 500), (timer) {
      if (!mounted) {
        timer.cancel();
        return;
      }

      setState(() {
        if (_downloadProgress < 0.95) {
          _downloadProgress += 0.05;
        } else {
          _downloadProgress = 1.0;
          _isDownloading = false;
          timer.cancel();
        }
      });
    });
  }

  final ValueNotifier<bool> _allowInteractionNotifier = ValueNotifier(false);

  Widget _buildEnhancedInteractiveViewer({
    required Widget child,
    bool enablePanningWhenUnzoomed = true,
    double minScale = 1.0,
    double maxScale = 4.0,
    BoxFit? contentFill,
  }) {
    void updatePointerState(int delta) {
      _pointerCount += delta;
      if (_pointerCount < 0) _pointerCount = 0;
      final bool shouldAllow = _pointerCount >= 2;
      if (_allowInteractionNotifier.value != shouldAllow) {
        _allowInteractionNotifier.value = shouldAllow;
      }
    }

    return Listener(
      onPointerDown: (event) {
        updatePointerState(1);
      },
      onPointerUp: (event) {
        updatePointerState(-1);

        if (_pointerCount == 0) {
          final currentScale = _transformationController.value
              .getMaxScaleOnAxis();
          if (currentScale < 1.0) {
            _isZoomed = false;
            _zoomTween.begin = _transformationController.value;
            _zoomTween.end = Matrix4.identity();
            _zoomAnimationController.reset();
            _zoomAnimationController.forward();
          }
        }
      },
      onPointerCancel: (event) {
        updatePointerState(-1);

        if (_pointerCount == 0) {
          final currentScale = _transformationController.value
              .getMaxScaleOnAxis();
          if (currentScale < 1.0) {
            _isZoomed = false;
            _zoomTween.begin = _transformationController.value;
            _zoomTween.end = Matrix4.identity();
            _zoomAnimationController.reset();
            _zoomAnimationController.forward();
          }
        }
      },
      child: ValueListenableBuilder<bool>(
        valueListenable: _allowInteractionNotifier,
        builder: (context, allowInteraction, _) {
          final bool enablePan = allowInteraction && enablePanningWhenUnzoomed;
          return InteractiveViewer(
            transformationController: _transformationController,
            minScale: minScale,
            maxScale: maxScale,
            scaleEnabled:
                allowInteraction &&
                !isItemExpired &&
                !(widget.isDeleted == true),
            panEnabled:
                enablePan && !isItemExpired && !(widget.isDeleted == true),
            onInteractionUpdate: (details) {
              if (isItemExpired || widget.isDeleted == true) return;
              if (details.scale > 1.0) _isZoomed = true;
            },
            onInteractionEnd: (details) {
              final currentScale = _transformationController.value
                  .getMaxScaleOnAxis();
              if (currentScale < 1.0) {
                _isZoomed = false;
                _zoomTween.begin = _transformationController.value;
                _zoomTween.end = Matrix4.identity();
                _zoomAnimationController.reset();
                _zoomAnimationController.forward();
              }
            },
            child: SizedBox.expand(child: child),
          );
        },
      ),
    );
  }

  String get finalContentFill {
    // Check if the item is a collectible type
    final isCollectible =
        widget.channelMessageModel?.item?.title == 'Punkster Collectible' ||
        widget.chatMessage?.item?.tokenId == '1' ||
        widget.channelMessageModel?.item?.title == 'Punkster Collectible' ||
        widget.chatMessage?.resellItem?.tokenId == '1';

    if (isCollectible) {
      return "BoxFit.cover";
    }

    if (widget.fromImageTile == true ||
        (isItemExpired || widget.isDeleted == true))
      return "BoxFit.cover";

    final d = widget.discoveryModel?.attachment?.contentFill;
    if (d != null && d.isNotEmpty) return d;

    final c = widget.channelMessageModel?.item?.attachment?.contentFill;
    if (c != null && c.isNotEmpty) return c;

    final chat = widget.chatMessage?.item?.attachment?.contentFill;
    if (chat != null && chat.isNotEmpty) return chat;

    if (chat != null && chat.isNotEmpty) return chat;

    return "BoxFit.contain"; // default }
  }

  Widget _buildSafeSlideTransition({
    required Animation<Offset> position,
    required Widget child,
  }) {
    return AnimatedBuilder(
      animation: position,
      child: child,
      builder: (context, child) {
        if (!position.value.isFinite) {
          return const SizedBox.shrink();
        }
        return SlideTransition(position: position, child: child!);
      },
    );
  }

  Future<void> _maybeAcquireChannelController() async {
    final url = widget.mediaUrl;
    if(widget.isFromProfile ?? false) return;
    final isChannelContext =
        (widget.invokedOn == 'channel') || (widget.isChannel == true);
    final isOnlineVideo =
        widget.offlineFileName == null || widget.offlineFileName!.isEmpty;
    if (!widget.isVideo || !isChannelContext || url.isEmpty || !isOnlineVideo )
      return;
    try {
      final ctrl = await ChannelVideoPool.instance.acquireFull(
        url,
        autoPlay: false,
        muted: widget.isMuted ?? true,
      );
      if (!mounted) {
        await ChannelVideoPool.instance.release(url);
        return;
      }
      setState(() {
        _channelPoolController = ctrl;
        _pooledUrl = url;
      });
    } catch (_) {
      // Fallback to normal path if pooling fails.
    }
  }

  void _checkOfflineFileExists() async {
    if (widget.offlineFileName != null && widget.offlineFileName!.isNotEmpty) {
      try {
        final exists = await File(widget.offlineFileName!).exists();
        if (mounted) {
          setState(() {
            _offlineFileExists = exists;
          });
        }
      } catch (e) {
        if (mounted) {
          setState(() {
            _offlineFileExists = false;
          });
        }
      }
    } else {
      if (mounted) {
        setState(() {
          _offlineFileExists = false;
        });
      }
    }
  }

  void _checkPreloadedFileExists() async {
    if (widget.preloadedImageFile != null &&
        widget.preloadedImageFile!.path.isNotEmpty) {
      try {
        final exists = await widget.preloadedImageFile!.exists();
        if (mounted) {
          setState(() {
            _preloadedFileExists = exists;
          });
        }
      } catch (e) {
        if (mounted) {
          setState(() {
            _preloadedFileExists = false;
          });
        }
      }
    } else {
      if (mounted) {
        setState(() {
          _preloadedFileExists = false;
        });
      }
    }
  }

  void _loadHeaders() async {
    final urlToFetch = widget.mediaUrl.isNotEmpty
        ? widget.mediaUrl
        : widget.thumbnailUrl;

    if (urlToFetch != null &&
        urlToFetch.isNotEmpty &&
        urlToFetch.startsWith('http')) {
      final fetchedHeaders = await VideoCookieService.getVideoHeaders(
        urlToFetch,
        callerTag: "channel-content-popup",
      );

      if (fetchedHeaders.isEmpty) {
        _retryLoadHeaders();
      }

      try {
        if (widget.thumbnailUrl != null && widget.thumbnailUrl!.isNotEmpty) {
          await CachedNetworkImage.evictFromCache(widget.thumbnailUrl!);
        }
        if (widget.mediaUrl.isNotEmpty) {
          await CachedNetworkImage.evictFromCache(widget.mediaUrl);
        }
      } catch (e) {}

      final changed = !mapEquals(headers, fetchedHeaders);
      if (mounted && changed) {
        setState(() {
          headers = fetchedHeaders;
          _headersFetchTimestamp = DateTime.now().millisecondsSinceEpoch;
          _headersLoaded = true;
        });
        _evaluateShouldBlockOnce();
      } else if (mounted && !changed) {
        setState(() {
          _headersLoaded = true;
        });
      }
    } else {
      if (mounted) {
        setState(() {
          _headersLoaded = true;
        });
      }
    }
  }

  void _retryLoadHeaders() {
    if (_headersRetryCount < 3) {
      _headersRetryCount++;
      Future.delayed(const Duration(seconds: 1), () {
        if (mounted) {
          _loadHeaders();
        }
      });
    }
  }

  void _startTimer() {
    _timer = Timer.periodic(const Duration(seconds: 1), (timer) {
      if (mounted) {
        getTimerValues();
        setState(() {});
      }
    });
  }

  void _handleScroll() {
    if (!mounted) return;

    setState(() {
      _showTopFade = _scrollController.offset > 2;
      _showBottomFade =
          _scrollController.offset <
          (_scrollController.position.maxScrollExtent - 2);
    });
  }

  String calculateRemainingTime(String saleEndTimeStr, String currentTimeStr) {
    DateTime saleEndTime = DateTime.parse(saleEndTimeStr).toUtc();
    DateTime currentTime = DateTime.parse(currentTimeStr).toUtc();
    Duration difference = saleEndTime.difference(currentTime);
    if (difference.isNegative) {
      return "Sale has already ended.";
    }
    int hours = difference.inHours;
    int minutes = difference.inMinutes % 60;
    return "${hours.toString().padLeft(2, '0')}:${minutes.toString().padLeft(2, '0')}";
  }

  void toggleImageExpanded() {
    if (widget.hidePageIndicatorDots != null && widget.showIndicator != null) {
      widget.hidePageIndicatorDots!(!widget.showIndicator!);
    }

    setState(() {
      isImageExpanded = !isImageExpanded;
    });

    if (isImageExpanded) {
      _animationController.reverse();
    } else {
      _animationController.forward();
    }
  }

  DateTime convertToIST(String utcTime) {
    DateTime parsedUtcTime = DateTime.parse(utcTime).toUtc();
    return parsedUtcTime.add(const Duration(hours: 5, minutes: 30));
  }

  void getTimerValues() {
    if (widget.discoveryModel?.saleEndTime != null ||
        widget.channelMessageModel?.item?.saleEndTime != null) {
      var endTime =
          widget.discoveryModel?.saleEndTime ??
          widget.channelMessageModel?.item?.saleEndTime ??
          '2024-09-08T22:06:44Z';

      DateTime saleEndTime = convertToIST(endTime);
      DateTime currentTime = convertToIST(DateTime.now().toUtc().toString());

      if (currentTime.isAfter(saleEndTime) ||
          saleEndTime.isAtSameMomentAs(currentTime)) {
        time = DateTime.now().toIso8601String();
        setState(() {
          isItemExpired = true;
        });
        _timer?.cancel();
      } else {
        Duration difference = saleEndTime.difference(currentTime);
        int hours = difference.inHours;
        int minutes = difference.inMinutes % 60;
        int seconds = difference.inSeconds % 60;

        if (hours == 0 && minutes == 59) {
          _timer?.cancel();
          _timer = Timer.periodic(const Duration(seconds: 1), (timer) {
            setState(() {
              if (seconds > 0) {
                seconds--;
              } else if (minutes > 0) {
                minutes--;
                seconds = 59;
              }

              if (minutes == 0 && seconds == 0) {
                _timer?.cancel();
                isItemExpired = true;
              }

              time =
                  "${minutes.toString().padLeft(2, '0')}m:${seconds.toString().padLeft(2, '0')}s";
            });
          });
        } else {
          time =
              "${hours.toString().padLeft(2, '0')}h:${minutes.toString().padLeft(2, '0')}m";
        }
      }
    }
  }

  Stack _contentCardBackDetails(
    BuildContext context,
    ChannelPopupController popupController,
  ) {
    return Stack(
      children: [
        Container(
          height: popupHeight(context),
          width: double.maxFinite,
          color: context.read<ThemeController>().isDarkMode
              ? AppColors.darkBackgroundColor
              : Colors.white,
          padding: const EdgeInsets.only(top: 15.0),
          child: popupController.isInfoVisible
              ? EntireCardWidget(
                  channelId: widget.channelId,
                  messageId: widget.messageId,
                  chatId: widget.chatId,
                  // chatId: widget.chatMessage.,
                  channelMessageId: widget.channelMessageId,
                  isFromDownload: widget.isFromDownload,
                  discoveryModel: widget.discoveryModel,
                  isFromOtherUserProfile: widget.isFromOtherUserProfile,
                  isOwnChannel: widget.isOwnChannel!,
                  isItemExpired: widget.isItemExpired,
                  itemName: widget.itemName ?? " ",
                  itemType: widget.itemType,
                  dateCreated: widget.dateCreated,
                  qty: widget.qty,
                  ctx: context,
                  fileSize: widget.fileSize,
                  height: widget.height.toString(),
                  imageUrl: widget.mediaUrl,
                  isPixelated: widget.isPixelated,
                  isStealth: widget.isStealth,
                  username: widget.username,
                  width: widget.width.toString(),
                  isOwnByMe: widget.isOwned,
                  id: widget.discoveryModel != null
                      ? widget.discoveryModel!.id ?? ''
                      : '',
                  tokenId: widget.discoveryModel != null
                      ? widget.discoveryModel!.tokenId ?? ''
                      : '',
                  attachmentId: widget.discoveryModel != null
                      ? widget.discoveryModel!.attachment!.id ?? " "
                      : " ",
                  royalties: widget.royalties,
                  premiumPost: widget.premiumPost ?? false,
                  itemId: widget.itemId,
                  isPrivate: widget.isPrivate,
                  isShadow: widget.isShadow,
                  remQty: widget.remQty,
                  ownedQuantity: widget.ownedQuantity,
                  usagePermissionUntil: widget.usagePermissionUntil,
                  disclaimer: widget.disclaimer,
                  isGroup: widget.isGroup,
                  userId: widget.userId,
                  isChat: widget.isChat,
                  isVideo: widget.isVideo,
                  resellItemId:
                      widget.channelMessageModel?.type == "resell_item"
                      ? widget.resellItemId
                      : null,
                  isTemporaryMessage: widget.isTemporaryMessage,
                )
              : popupController.isBuyerListVisible
              ? (widget.isCreated == true)
                    ? OwnBuyersListPopup(
                        itemId:
                            (widget.channelMessageModel?.type == "resell_item")
                            ? widget.channelMessageModel?.resellItem?.itemId ??
                                  widget.itemId!
                            : (widget.chatMessage?.type == "resell_item")
                            ? widget.chatMessage?.resellItem?.itemId ??
                                  widget.itemId!
                            : widget.itemId!,
                        itemPrice: widget.price!,
                        isFromDiscovery: true,
                        onOpenContentDetails: false,
                        onBackPressed: () {
                          if (popupController.isBuyerListVisible ||
                              popupController.isPurchaseHistoryVisible) {
                            popupController.showInfo();
                          } else {
                            popupController.hideAll();
                          }
                        },
                        isOwnerList: widget.username == "dappunk",
                      )
                    : OthersBuyersList(
                        isFromDiscovery: true,
                        itemId:
                            (widget.channelMessageModel?.type == "resell_item")
                            ? widget.channelMessageModel?.resellItem?.itemId ??
                                  widget.itemId!
                            : (widget.chatMessage?.type == "resell_item")
                            ? widget.chatMessage?.resellItem?.itemId ??
                                  widget.itemId!
                            : widget.itemId!,
                        isOwnerList: widget.username == "dappunk",
                      )
              : popupController.isPurchaseHistoryVisible
              ? PurchaseHistoryCard(
                  itemId: (widget.channelMessageModel?.type == "resell_item")
                      ? widget.channelMessageModel?.resellItem?.itemId ??
                            widget.itemId!
                      : (widget.chatMessage?.type == "resell_item")
                      ? widget.chatMessage?.resellItem?.itemId ?? widget.itemId!
                      : widget.itemId!,
                  isFromOtherUserProfile: widget.isFromOtherUserProfile,
                  onBackPressed: () {
                    if (popupController.isBuyerListVisible ||
                        popupController.isPurchaseHistoryVisible) {
                      popupController.showInfo();
                    } else {
                      popupController.hideAll();
                    }
                  },
                )
              : popupController.isBuyNowVisible
              ? Container() // BuyNow now navigates to full screen
              : popupController.isChannelListVisible
              ? BlocChannelListPopup(isFromDiscovery: true)
              : Container(),
        ),
        // todo: move this in  line with the title
        if (widget.onOpenContentDetails == false && _showBackButton) ...[
          Positioned(
            top: 30,
            left: 20,
            child: InkWell(
              highlightColor: Colors.transparent,
              onTap: () {
                if (popupController.isBuyerListVisible ||
                    popupController.isPurchaseHistoryVisible) {
                  popupController.showInfo();
                } else {
                  popupController.hideAll();
                }
              },
              child: const DpSvg(
                height: 22,
                assetName: AppAssets.backButtonIcon,
              ),
            ),
          ),
        ],
        if (widget.onOpenContentDetails == true &&
            !popupController.isInfoVisible &&
            _showBackButton)
          Positioned(
            top: 30,
            left: 20,
            child: InkWell(
              highlightColor: Colors.transparent,
              onTap: () {
                if (popupController.isBuyerListVisible ||
                    popupController.isPurchaseHistoryVisible) {
                  popupController.showInfo();
                } else {
                  popupController.hideAll();
                }
              },
              child: const DpSvg(
                height: 22,
                assetName: AppAssets.backButtonIcon,
              ),
            ),
          ),
      ],
    );
  }

  Container _contentCardFrontMedia(
    BuildContext context,
    ChannelPopupController popupController,
    ThemeController themeProvider,
  ) {
    _ImageRenderMode _resolveImageMode() {
      if (widget.isStealth == true && widget.isOwned == false) {
        return _ImageRenderMode.stealth;
      }

      if (widget.remQty == 0) {
        return _ImageRenderMode.soldOut;
      }

      if (widget.isOwned) {
        return _ImageRenderMode.owned;
      }

      if ((!widget.isItemExpired && widget.remQty != 0) ||
          widget.isCreated ||
          widget.mediaTypeEnum == 'attachment' ||
          widget.isShadow) {
        return _ImageRenderMode.active;
      }

      return _ImageRenderMode.expired;
    }

    _ImageRenderer _resolveRenderer({
      required bool offlineExists,
      required bool preloadedExists,
    }) {
      if (widget.offlineFileName != null &&
          widget.offlineFileName!.isNotEmpty &&
          offlineExists) {
        return _ImageRenderer.offlineFile;
      }

      if (widget.preloadedImageFile != null &&
          widget.preloadedImageFile!.path.isNotEmpty &&
          preloadedExists) {
        return _ImageRenderer.preloadedFile;
      }

      if (widget.thumbnailUrl != null && widget.thumbnailUrl!.isNotEmpty) {
        return _ImageRenderer.fadeThumbnail;
      }

      return _ImageRenderer.cachedNetwork;
    }

    BoxFit _resolveFit() {
      if (widget.username == "dappunk") return BoxFit.cover;

      if (widget.isDeleted == true ||
          widget.isItemExpired ||
          widget.fromImageTile == true) {
        return BoxFit.cover;
      }

      return BoxFit.contain;
    }

    Widget _buildPreloadedImage(BoxConstraints constraints) {
      return Image.file(
        widget.preloadedImageFile!,
        height: constraints.maxHeight,
        width: constraints.maxWidth,
        fit: _resolveFit(),
        errorBuilder: (_, __, ___) =>
            const Icon(Icons.error, color: Colors.red),
      );
    }

    Widget _buildThumbnailFade(
      BoxConstraints constraints,
      bool blur,
      bool enableInteraction,
    ) {
      return ThumbnailToOriginalFadeImage(
        thumbnailUrl: widget.thumbnailUrl,
        originalUrl: widget.mediaUrl,
        offlineFileName: widget.offlineFileName,
        width: constraints.maxWidth,
        height: constraints.maxHeight,
        fit: _resolveFit(),
        isBlur: blur,
        isDeleted: widget.isDeleted!,
        isItemExpired: widget.isItemExpired,
        enableInteractiveViewer: enableInteraction,
        transformationController: _transformationController,
      );
    }

    Widget _buildImage(
      BoxConstraints constraints,
      bool blur,
      bool enableInteraction,
    ) {
      return FutureBuilder<List<bool>>(
        future: Future.wait([
          widget.offlineFileName != null && widget.offlineFileName!.isNotEmpty
              ? File(widget.offlineFileName!).exists()
              : Future.value(false),
          widget.preloadedImageFile != null
              ? widget.preloadedImageFile!.exists()
              : Future.value(false),
        ]),
        builder: (context, snapshot) {
          if (!snapshot.hasData) {
            return const Center(child: CircularProgressIndicator());
          }

          final offlineExists = snapshot.data![0];
          final preloadedExists = snapshot.data![1];

          switch (_resolveRenderer(
            offlineExists: offlineExists,
            preloadedExists: preloadedExists,
          )) {
            case _ImageRenderer.offlineFile:
              return Image.file(
                File(widget.offlineFileName!),
                fit: _resolveFit(),
              );

            case _ImageRenderer.preloadedFile:
              return _buildPreloadedImage(constraints);

            case _ImageRenderer.fadeThumbnail:
              return _buildThumbnailFade(constraints, blur, enableInteraction);

            case _ImageRenderer.cachedNetwork:
              return DpCachedNetworkImage(
                fromProfile: true,
                placeHolderLoader: true,
                loadingTrue: true,
                height: constraints.maxHeight,
                width: constraints.maxWidth,
                fit: _resolveFit(),
                imageUrl: widget.mediaUrl.isEmpty
                    ? "https://dappunk.com/assets/images/placeholder.png"
                    : widget.mediaUrl,
                imagePath: widget.offlineFileName,
                isBlur: blur,
              );
          }
        },
      );
    }

    Widget _buildImageMedia(BoxConstraints constraints) {
      final mode = _resolveImageMode();

      switch (mode) {
        case _ImageRenderMode.stealth:
          return Image.asset(
            "assets/background-images/dappunk-stealth.png",
            height: constraints.maxHeight,
            width: constraints.maxWidth,
            fit: BoxFit.cover,
          );

        case _ImageRenderMode.soldOut:
          return Stack(
            fit: StackFit.expand,
            alignment: AlignmentDirectional.center,
            children: [
              _buildEnhancedInteractiveViewer(
                child: _buildImage(
                  constraints,
                  false,
                  widget.isDeleted! || widget.isItemExpired,
                ),
              ),
              if (widget.isDeleted! && !widget.isFromProfile!)
                ItemExpiredMessageDisplay(
                  isShadow: widget.isShadow,
                  isTimerVisible:
                      !widget.isShadow && !(widget.fromImageTile == true),
                ),
              if ((widget.nonPixelatedTile && !widget.isPixelated) &&
                  !(widget.isDiscovery!) &&
                  !widget.isFromProfile!)
                const SoldOutQverlay(),
            ],
          );

        case _ImageRenderMode.owned:
          return Stack(
            fit: StackFit.expand,
            children: [
              _buildEnhancedInteractiveViewer(
                child: _buildImage(
                  constraints,
                  false,
                  widget.isDeleted! || widget.isItemExpired,
                ),
              ),
              if (widget.fromOwnedItems!)
                OwnedOuantityBadge(
                  ownedQuantity: widget.ownedQuantity!,
                  qty: widget.qty,
                  fromOwnedItems: widget.fromOwnedItems!,
                  remQty: widget.remQty,
                ),
            ],
          );

        case _ImageRenderMode.active:
          return _buildEnhancedInteractiveViewer(
            child: _buildImage(
              constraints,
              true,
              widget.isDeleted! || widget.isItemExpired,
            ),
          );

        case _ImageRenderMode.expired:
          return Stack(
            fit: StackFit.expand,
            children: [
              _buildEnhancedInteractiveViewer(
                child: _buildImage(constraints, false, true),
              ),
              if (!widget.isFromProfile!)
                ItemExpiredMessageDisplay(
                  isShadow: widget.isShadow,
                  isTimerVisible: !(widget.fromImageTile == true),
                ),
            ],
          );
      }
    }

    Widget _buildVideoMedia (BoxConstraints constraints){
      print("fjhdsbfjfjb videooo");
      /* For expired marketplace items or DELETED items, show thumbnail instead of video player */
      if ((isItemExpired || widget.isDeleted == true) &&
          widget.itemType != 'attachment') {
         return Stack(
          fit: StackFit.expand,
          alignment: Alignment.center,
          children: [
            _buildEnhancedInteractiveViewer(
              child: ThumbnailToOriginalFadeImage(
                thumbnailUrl: widget.thumbnailUrl,
                originalUrl: widget.thumbnailUrl ?? widget.mediaUrl,
                offlineFileName: widget.offlineFileName,
                width: constraints.maxWidth,
                height: constraints.maxHeight,
                fit: widget.username == "dappunk"
                    ? BoxFit.cover
                    : ((widget.fromImageTile == true ||
                    widget.isDeleted == true)
                    ? BoxFit.cover
                    : BoxFit.contain),
                isBlur: true,
                isDeleted: widget.isDeleted!,
                isItemExpired: isItemExpired,
                enableInteractiveViewer: true,
                transformationController: _transformationController,
              ),
            ),
            if (!widget.isFromProfile!)
              ItemExpiredMessageDisplay(
                isShadow: widget.isShadow,
                isTimerVisible: false,
              ),
          ],
        );
      } else {
        print("fjhdsbfjfjb videooo 1");
        return customVideoPlayer(constraints);
      }
    }
    return Container(
      color: AppColors.darkBackgroundColor,
      height: popupHeight(context),
      width: popupWidth(context),
      child: Stack(
        children: [
          LayoutBuilder(
            builder: (context, constraints) {
              Widget mediaWidget;

              if (widget.mediaTypeEnum == MediaTypeEnum.image) {
                mediaWidget = _buildImageMedia(constraints);
              } else if (widget.mediaTypeEnum == MediaTypeEnum.video) {
                mediaWidget = _buildVideoMedia(constraints);
              } else {
                mediaWidget = Stack(
                  fit: StackFit.expand,
                  alignment: Alignment.center,
                  children: [
                    _buildEnhancedInteractiveViewer(
                      child: ThumbnailToOriginalFadeImage(
                        thumbnailUrl: widget.thumbnailUrl,
                        originalUrl: widget.mediaUrl.isEmpty
                            ? "https://dappunk.com/assets/images/placeholder.png"
                            : widget.mediaUrl,
                        offlineFileName: widget.offlineFileName,
                        width: constraints.maxWidth,
                        height: constraints.maxHeight,
                        fit: widget.username == "dappunk"
                            ? BoxFit.cover
                            : (widget.isDeleted == true ||
                                  isItemExpired ||
                                  widget.fromImageTile == true)
                            ? BoxFit.cover
                            : BoxFit.contain,
                        isBlur:
                            isItemExpired ||
                            widget.remQty == 0 ||
                            widget.isDeleted!,
                        isDeleted: widget.isDeleted!,
                        isItemExpired: isItemExpired,
                        enableInteractiveViewer: true,
                        transformationController: _transformationController,
                      ),
                    ),
                    if (!widget.isFromProfile!)
                      ItemExpiredMessageDisplay(
                        isShadow: widget.isShadow,
                        isTimerVisible:
                            !(widget.isDeleted == true) &&
                            isItemExpired &&
                            !(widget.fromImageTile == true),
                      ),
                  ],
                );
              }

              if (widget.username == "dappunk") {
                mediaWidget = FittedBox(
                  fit: BoxFit.cover,
                  clipBehavior: Clip.hardEdge,
                  child: SizedBox(
                    width: constraints.maxWidth,
                    height: constraints.maxHeight,
                    child: mediaWidget,
                  ),
                );
              }
              return Stack(
                fit: StackFit.expand,
                children: [
                  mediaWidget,
                  if ((widget.mediaTypeEnum == MediaTypeEnum.image &&
                          widget.remQty > 0 &&
                          !isItemExpired &&
                          !widget.isShadow) &&
                      widget.fromOwnedItems == false)
                    _RemainingQuantity(widget: widget),
                  _BuildDownloadProgressOverlay(widget: widget),
                  if (widget.mediaTypeEnum == MediaTypeEnum.image &&
                      time != "" &&
                      !isItemExpired)
                    Positioned(
                      left: 11,
                      bottom: 11,
                      child: CountdownTimer(initialTime: widget.timeFromChat),
                    ),
                  _BuildDownloadProgressOverlay(widget: widget),
                  if (widget.isShadow &&
                      !popupController.isInfoVisible &&
                      isVideoItem! == false &&
                      widget.isDeleted == false)
                    Positioned(
                      top: 12.0,
                      right: 12.0,
                      child: widget.isLoading
                          ? const CircularProgressIndicator(
                              color: AppColors.mediumGrey,
                            )
                          : InkWell(
                              onTap: () {
                                setState(() {
                                  shadowACPopupDialog(
                                    context,
                                    contentCard: true,
                                    disclaimer: getTranslated(
                                      'shadow_content_disclaimer',
                                      context,
                                    )!,
                                    buttonText: "Got it",
                                    onTap: () => Navigator.pop(context),
                                  );
                                });
                              },
                              child: SvgPicture.asset(
                                AppAssets.infoIcon,
                                height: 20,
                              ),
                            ),
                    ),
                  if (isVideoItem!)
                    const SizedBox.shrink()
                  else if (widget.isDeleted == false &&
                      widget.mediaTypeEnum == MediaTypeEnum.image &&
                      widget.isPixelatedCardSlide != true &&
                      widget.fromImageTile != true)
                    Positioned(
                      bottom: isImageExpanded ? 35 : null,
                      right: isImageExpanded ? 12 : null,
                      child: isImageExpanded
                          ? _buildSafeSlideTransition(
                              position: _expandIconSlideAnimation,
                              child: InkWell(
                                onTap: toggleImageExpanded,
                                child: Container(
                                  decoration: BoxDecoration(
                                    borderRadius: BorderRadius.circular(20),
                                    color: const Color(
                                      0xff000000,
                                    ).withOpacity(0.30),
                                  ),
                                  child: SvgPicture.asset(
                                    isImageExpanded
                                        ? AppAssets.expandIcon
                                        : AppAssets.shrinkIcon,
                                    width: 25,
                                  ),
                                ),
                              ),
                            )
                          : const SizedBox.shrink(),
                    )
                  else
                    const SizedBox.shrink(),
                  if (!isImageExpanded)
                    Positioned(
                      bottom: 0,
                      left: 0,
                      right: 0,
                      child: Column(
                        mainAxisSize: MainAxisSize.min,
                        crossAxisAlignment: CrossAxisAlignment.end,
                        children: [
                          _buildSafeSlideTransition(
                            position: _expandIconSlideAnimation,
                            child: Padding(
                              padding: const EdgeInsets.fromLTRB(
                                UIConstants.baseMargin * 2,
                                UIConstants.baseMargin * 2,
                                UIConstants.baseMargin * 1.5,
                                UIConstants.baseMargin * 1.5,
                              ),
                              child: InkWell(
                                onTap: toggleImageExpanded,
                                child: Container(
                                  decoration: BoxDecoration(
                                    borderRadius: BorderRadius.circular(20),
                                    color: const Color(
                                      0xff000000,
                                    ).withOpacity(0.30),
                                  ),
                                  child: FutureBuilder<bool>(
                                    future: _shouldBlockVideoPlayback(),
                                    builder: (context, processingSnapshot) {
                                      final isProcessing =
                                          processingSnapshot.data ?? true;
                                      if (isProcessing) {
                                        return const SizedBox.shrink();
                                      }
                                      return SvgPicture.asset(
                                        AppAssets.shrinkIcon,
                                        width: 25,
                                      );
                                    },
                                  ),
                                ),
                              ),
                            ),
                          ),
                          _buildSafeSlideTransition(
                            position: _slideAnimation,
                            child: Container(
                              decoration: BoxDecoration(
                                color: themeProvider.isDarkMode
                                    ? Colors.black.withOpacity(0.8)
                                    : Colors.white.withOpacity(0.8),
                              ),
                              width: popupWidth(context),
                              padding: const EdgeInsets.fromLTRB(0, 0, 0, 0),
                              child: Padding(
                                padding: const EdgeInsets.only(
                                  left: 18,
                                  right: 18,
                                  top: 10,
                                  bottom: 10,
                                ),
                                child: Column(
                                  crossAxisAlignment: CrossAxisAlignment.end,
                                  children: [
                                    Row(
                                      crossAxisAlignment:
                                          CrossAxisAlignment.start,
                                      mainAxisAlignment:
                                          MainAxisAlignment.start,
                                      children: [
                                        Expanded(
                                          child: Column(
                                            mainAxisSize: MainAxisSize.min,
                                            crossAxisAlignment:
                                                CrossAxisAlignment.start,
                                            mainAxisAlignment:
                                                MainAxisAlignment.start,
                                            children: [
                                              LayoutBuilder(
                                                builder: (context, constraints) {
                                                  final TextSpan textSpan =
                                                      TextSpan(
                                                        text:
                                                            widget.description,
                                                        style: const TextStyle(
                                                          fontWeight:
                                                              FontWeight.w500,
                                                          fontSize: 14,
                                                        ),
                                                      );
                                                  final TextPainter
                                                  textPainter =
                                                      TextPainter(
                                                        text: textSpan,
                                                        textDirection:
                                                            TextDirection.ltr,
                                                        maxLines: null,
                                                      )..layout(
                                                        maxWidth: constraints
                                                            .maxWidth,
                                                      );

                                                  final double textHeight =
                                                      textPainter.height;
                                                  double maxHeight =
                                                      MediaQuery.of(
                                                        context,
                                                      ).size.height /
                                                      7;

                                                  if (textHeight > maxHeight) {
                                                    return Column(
                                                      crossAxisAlignment:
                                                          CrossAxisAlignment
                                                              .start,
                                                      children: [
                                                        if (widget
                                                                .title
                                                                .isNotEmpty ||
                                                            (widget.itemName !=
                                                                    null &&
                                                                widget
                                                                    .itemName!
                                                                    .isNotEmpty)) ...[
                                                          Text(
                                                            widget
                                                                    .title
                                                                    .isNotEmpty
                                                                ? widget.title
                                                                : widget.itemName ??
                                                                      "",
                                                            style:
                                                                const TextStyle(
                                                                  fontWeight:
                                                                      FontWeight
                                                                          .w600,
                                                                  fontSize: 15,
                                                                  fontFamily:
                                                                      'Poppins',
                                                                ),
                                                          ),
                                                          const SizedBox(
                                                            height: 4,
                                                          ),
                                                        ],
                                                        SizedBox(
                                                          height: maxHeight,
                                                          child: ShaderMask(
                                                            shaderCallback: (Rect bounds) {
                                                              return LinearGradient(
                                                                begin: Alignment
                                                                    .topCenter,
                                                                end: Alignment
                                                                    .bottomCenter,
                                                                colors: [
                                                                  Colors.white
                                                                      .withOpacity(
                                                                        _showTopFade
                                                                            ? 0.1
                                                                            : 1.0,
                                                                      ),
                                                                  Colors.white,
                                                                  Colors.white,
                                                                  Colors.white
                                                                      .withOpacity(
                                                                        _showBottomFade
                                                                            ? 0.1
                                                                            : 1.0,
                                                                      ),
                                                                ],
                                                                stops: const [
                                                                  0.0,
                                                                  0.15,
                                                                  0.85,
                                                                  1.0,
                                                                ],
                                                              ).createShader(
                                                                bounds,
                                                              );
                                                            },
                                                            blendMode:
                                                                BlendMode.dstIn,
                                                            child: SingleChildScrollView(
                                                              controller:
                                                                  _scrollController,
                                                              child: Text(
                                                                widget
                                                                    .description,
                                                                style: const TextStyle(
                                                                  fontWeight:
                                                                      FontWeight
                                                                          .w500,
                                                                  fontSize: 14,
                                                                ),
                                                              ),
                                                            ),
                                                          ),
                                                        ),
                                                      ],
                                                    );
                                                  } else {
                                                    return Column(
                                                      crossAxisAlignment:
                                                          CrossAxisAlignment
                                                              .start,
                                                      children: [
                                                        if (widget
                                                                .title
                                                                .isNotEmpty ||
                                                            (widget.itemName !=
                                                                    null &&
                                                                widget
                                                                    .itemName!
                                                                    .isNotEmpty))
                                                          Column(
                                                            crossAxisAlignment:
                                                                CrossAxisAlignment
                                                                    .start,
                                                            children: [
                                                              Text(
                                                                widget
                                                                        .title
                                                                        .isNotEmpty
                                                                    ? widget
                                                                          .title
                                                                    : widget.itemName ??
                                                                          "",
                                                                style: const TextStyle(
                                                                  fontWeight:
                                                                      FontWeight
                                                                          .w600,
                                                                  fontSize: 15,
                                                                  fontFamily:
                                                                      'Poppins',
                                                                ),
                                                              ),
                                                              const SizedBox(
                                                                height: 4,
                                                              ),
                                                            ],
                                                          ),
                                                        Text(
                                                          widget.description,
                                                          style:
                                                              const TextStyle(
                                                                fontWeight:
                                                                    FontWeight
                                                                        .w500,
                                                                fontSize: 14,
                                                              ),
                                                        ),
                                                      ],
                                                    );
                                                  }
                                                },
                                              ),
                                            ],
                                          ),
                                        ),
                                        Visibility(
                                          visible: true,
                                          child: InkWell(
                                            onTap: () {
                                              print("Button tapped");

                                              popupController
                                                  .toggleInfoVisibility();

                                              setState(() {});
                                            },
                                            child: Padding(
                                              padding: const EdgeInsets.only(
                                                left: 13,
                                                right: 3.5,
                                                top: 2.3,
                                                bottom: 2.3,
                                              ),
                                              child: SvgPicture.asset(
                                                color: themeProvider.isDarkMode
                                                    ? Colors.white
                                                    : AppColors.dappunkGrey,
                                                AppAssets.moreOptionsVertIcon,
                                                height: 18,
                                              ),
                                            ),
                                          ),
                                        ),
                                      ],
                                    ),
                                  ],
                                ),
                              ),
                            ),
                          ),
                        ],
                      ),
                    )
                  else
                    const SizedBox.shrink(),
                  if (widget.isCreated == false &&
                      widget.isOwned == false &&
                      widget.isItemExpired == false &&
                      widget.isDeleted == false &&
                      widget.remQty != 0 &&
                      widget.mediaTypeEnum == MediaTypeEnum.video &&
                      !popupController.isAnyPopupVisible)
                    Positioned(
                      top: _getBannerTopPosition(constraints),
                      // Responsive positioning with 12px upward adjustment
                      right: 0,
                      child: const SlidingPreviewBanner(),
                    ),
                  // Add Video Processing Overlay for owned video content
                  _buildVideoProcessingOverlay(),
                  // Add Video Processing Info Banner for owned video content (on top)
                  _buildVideoProcessingBanner(constraints),
                ],
              );
            },
          ),
        ],
      ),
    );
  }

  Future<void> _evaluateShouldBlockOnce() async {
    if (_shouldBlockEvalFuture != null) return;
    _shouldBlockEvalFuture = (() async {
      try {
        final res = await _shouldBlockVideoPlayback();
        if (!mounted) return;
        if (_processingBlock != res) {
          setState(() {
            _processingBlock = res;
          });
        }
      } finally {
        _shouldBlockEvalFuture = null;
      }
    })();
  }

  Widget customVideoPlayer(BoxConstraints constraints) {
    // For attachments, don't block playback based on quantity
    // Attachments don't have quantity/expiry concepts like marketplace items
    final originalBlockCondition = widget.itemType == 'attachment'
        ? false // Never block attachments from playing
        : (((widget.isDeleted! ||
                      isItemExpired ||
                      (!widget.isOwnChannel! && widget.remQty == 0)) &&
                  (!widget.isOwned || widget.isDeleted!) &&
                  !widget.isFromProfile! &&
                  !widget.isShadow) ||
              (widget.isShadow && widget.isDeleted!));

    final shouldBlock = originalBlockCondition || _processingBlock;

    print("CustomVideoPlayer blocking status:");
    print("  itemType: ${widget.itemType}");
    print("  shouldBlock: $shouldBlock");
    print("  originalBlockCondition: $originalBlockCondition");
    print("  _processingBlock: $_processingBlock");

    return Center(
      child: Stack(
        alignment: Alignment.center,
        children: [
          Container(
            constraints: BoxConstraints(
              maxHeight: constraints.maxHeight,
              maxWidth: constraints.maxWidth,
            ),
            child: ImageFiltered(
              enabled:
                  widget.itemType != 'attachment' &&
                  (((widget.isDeleted! ||
                              isItemExpired ||
                              (!widget.isOwnChannel! && widget.remQty == 0)) &&
                          (!widget.isOwned || widget.isDeleted!) &&
                          !widget.isFromProfile! &&
                          !widget.isShadow) ||
                      (widget.isShadow && widget.isDeleted!)),
              imageFilter: ImageFilter.blur(sigmaX: 10, sigmaY: 10),
              child: CustomVideoPlayer(
                // use a stable key so the player isn't destroyed when headers change
                key: ValueKey('player_${widget.itemId}'),
                shouldBlockPlayback: false,
                isFromProfile:
                    (widget.isFromProfile == true) ||
                    (widget.isFromOtherUserProfile == true),
                itemId: widget.itemId,
                fromChannels: widget.fromChannels!,
                customVideoPlayerModel: CustomVideoPlayerModel(
                  httpHeaders: headers,
                  videoController:
                      _channelPoolController ?? widget.videoController,
                  videoPath:
                      (widget.offlineFileName != null &&
                          widget.offlineFileName!.isNotEmpty)
                      ? widget.offlineFileName!
                      : widget.mediaUrl,
                  videoType:
                      (widget.offlineFileName != null &&
                          widget.offlineFileName!.isNotEmpty)
                      ? VideoType.file
                      : VideoType.url,
                  isAutoPlay: true,
                  usePreloadedController:
                      _channelPoolController != null ||
                      widget.videoController != null,
                  previewDurationLimit:
                      (widget.isCreated == false &&
                          widget.isOwned == false &&
                          widget.isItemExpired == false &&
                          widget.isDeleted == false &&
                          widget.remQty != 0 &&
                          widget.isVideo)
                      ? 15
                      : null,
                ),
                // other props unchanged...
                title: widget.title,
                description: widget.description,
                remQty: widget.remQty,
                qty: widget.qty,
                remTime: time,
                isPixelated: widget.isPixelated,
                displayQuantity: widget.isShadow
                    ? false
                    : widget.displayQuantity,
                isShadow: widget.isShadow,
                itemName: widget.itemName,
                itemType: widget.itemType,
                dateCreated: widget.dateCreated,
                fileSize: widget.fileSize,
                height: widget.height,
                mediaUrl: widget.mediaUrl,
                isStealth: widget.isStealth,
                username: widget.username,
                width: widget.width,
                isOwned: widget.isOwned,
                discoveryModel: widget.discoveryModel,
                royalties: widget.royalties,
                premiumPost: widget.premiumPost,
                onFullScreenResult: widget.onFullScreenResult,
                onVideoSliderActive: widget.onVideoSliderActive,
                videoSourceType: widget.invokedOn ?? '',
                isOwnChannel: widget.isOwnChannel ?? false,
                isFromSwipeableDiscoveryView:
                    widget.isFromSwipeableDiscoveryView,
                contentFill: finalContentFill,
              ),
            ),
          ),
          // Don't show "YOU MISSED IT!" for attachment type videos
          // Attachments don't have expiry/quantity concepts
          if (widget.itemType != 'attachment' &&
              (((widget.isDeleted! ||
                          isItemExpired ||
                          (!widget.isOwnChannel! && widget.remQty == 0)) &&
                      (!widget.isOwned || widget.isDeleted!) &&
                      !widget.isFromProfile! &&
                      !widget.isShadow) ||
                  (widget.isShadow && widget.isDeleted!)))
            ItemExpiredMessageDisplay(
              isShadow: widget.isShadow,
              isTimerVisible:
                  !(widget.isDeleted == true) &&
                  isItemExpired &&
                  !widget.isShadow &&
                  !(widget.fromImageTile == true),
            ),
        ],
      ),
    );
  }

  // Future<void> onPayment(
  //   BuildContext context,
  //   String itemId,
  // ) async {
  //   final userController = Provider.of<UserController>(
  //     context,
  //     listen: false,
  //   );
  //   final paymentController = Provider.of<PaymentController>(
  //     context,
  //     listen: false,
  //   );

  //   if (itemId != "") {
  //     try {
  //       paymentController.currentItemId = itemId;
  //       final isGenerated = await paymentController.generatePaymentIntent(
  //         itemId: itemId,
  //       );

  //       if (!isGenerated[0]) {
  //         toast(context, isGenerated[1]);
  //         return;
  //       }

  //       final status =
  //           await paymentController.makePayment(clientSecret: isGenerated[1]);

  //       if (!status[0]) {
  //         toast(context, "Payment initiation has been canceled.");
  //         return;
  //       }

  //       if (context.mounted) {
  //         await openPopUpNoDismissal(context, const PaymentStatusPopup());

  //         if (paymentController.paymentStatus ==
  //             paymentController.statusList[11]) {
  //           await userController.getUserWalletDetails();
  //         }
  //       }

  //       paymentController.currentItemId = '';
  //     } catch (e) {
  //       log("$e -- buyingItem -- ItemTiles");
  //     }
  //   }
  // }
  dynamic get itemData {
    if (widget.channelId != null) {
      if (widget.channelMessageModel?.type == 'resell_item') {
        return widget.channelMessageModel?.resellItem;
      } else {
        return widget.channelMessageModel?.item;
      }
    } else {
      // Handle chat messages
      if (widget.chatMessage?.type == 'resell_item') {
        return widget.chatMessage?.resellItem;
      } else {
        return widget.chatMessage?.item;
      }
    }
  }

  void _navigateToBuyNowScreen(BuildContext context) {
    // Calculate imageUrl and imagePath same as onPayment function
    String? imageUrl;
    String? imagePath;

    if (widget.isOwnChannel != null && itemData != null) {
      imageUrl =
          "${itemData?.attachment?.path ?? ""}${itemData?.attachment?.type == AppConstants.kImage ? (itemData?.attachment?.filename ?? "") : (itemData?.attachment?.thumbnail ?? "")}";
      imagePath = itemData?.attachment?.type == AppConstants.kImage
          ? itemData?.attachment?.offlineFileName
          : itemData?.attachment?.offlineThumbnail;
    } else if (itemData != null) {
      imageUrl =
          "${itemData?.attachment!.path}${widget.chatMessage?.item?.attachment?.type == AppConstants.kImage ? itemData?.attachment!.filename : itemData?.attachment!.thumbnail}";
      imagePath =
          widget.chatMessage?.item?.attachment?.type == AppConstants.kImage
          ? widget.chatMessage?.item?.attachment?.offlineFileName
          : widget.chatMessage?.item?.attachment?.offlineThumbnail;
    }

    context.pushNamed(
      AppRouteNames.buyNowPaymentScreen,
      extra: {
        'isFromDiscovery': true,
        'isChannel': true,
        'isFromPurchaseHistory': widget.isFromPurchaseHistory,
        'itemId': widget.itemId,
        'maxQuantity': (widget.remQty).toString(),
        'offlineFileName': widget.offlineFileName,
        'mediaUrl': widget.mediaUrl,
        'mediaTypeEnum': widget.mediaTypeEnum,
        'imageUrl': imageUrl,
        'imagePath': imagePath,
        'isIndependent': true,
        'chatMessage': widget.isOwnChannel == null ? widget.chatMessage : null,
        'channelMessage': widget.isOwnChannel != null
            ? widget.channelMessageModel
            : null,
        'discoveryModel':
            widget.discoveryModel ??
            DiscoveryModel(
              id: widget.itemId,
              title: widget.title,
              description: widget.description,
              qty: widget.qty,
              price: widget.price,
              remQty: widget.remQty,
              type: widget.itemType,
              dateCreated: widget.dateCreated,
              royalties: widget.royalties.toString(),
              isNsfm:
                  (widget.channelMessageModel?.item?.isNsfm ??
                      widget.chatMessage?.item?.isNsfm) ??
                  false,
              stealth: widget.isStealth,
            ),
      },
    );
  }

  Future<void> onPayment(BuildContext context) async {
    String? imageUrl;
    String? imagePath;
    bool isImage = false;

    // await Provider.of<WebsocketController>(
    //                         context,
    //                         listen: false,
    //                       ).connectWebSocket();
    print("Buy now is being executed");
    print(
      "onPayment called - isOwnChannel: ${widget.isOwnChannel}, userId: ${widget.userId}",
    );
    // Socket is already initialized on login via UnifiedSocketService

    if (widget.channelId != null) {
      imageUrl =
          "${itemData?.attachment?.path ?? ""}${itemData?.attachment?.type == AppConstants.kImage ? (itemData?.attachment?.filename ?? "") : (itemData?.attachment?.thumbnail ?? "")}";
      imagePath = itemData?.attachment?.type == AppConstants.kImage
          ? itemData?.attachment?.offlineFileName
          : itemData?.attachment?.offlineThumbnail;
      isImage = itemData?.attachment?.type == AppConstants.kImage;
    } else {
      imageUrl =
          "${itemData?.attachment!.path}${widget.chatMessage?.item?.attachment?.type == AppConstants.kImage ? itemData?.attachment!.filename : itemData?.attachment!.thumbnail}";
      imagePath =
          widget.chatMessage?.item?.attachment?.type == AppConstants.kImage
          ? widget.chatMessage?.item?.attachment?.offlineFileName
          : widget.chatMessage?.item?.attachment?.offlineThumbnail;
      isImage =
          widget.chatMessage?.item?.attachment?.type == AppConstants.kImage;
    }

    final userController = Provider.of<UserController>(context, listen: false);
    final paymentController = Provider.of<PaymentController>(
      context,
      listen: false,
    );

    final itemId = itemData?.id?.toString() ?? "";

    // Check if this is a resell_item type
    final isResellItem =
        widget.channelMessageModel?.type == 'resell_item' ||
        widget.chatMessage?.type == 'resell_item';
    // print(
    //     "isResellItem: $isResellItem channel: ${widget.channelMessage?.type} chat: ${widget.chatMessage?.type}");

    // Allow purchase if:
    // - For chat messages: current user is not the message sender
    // - For channel messages: current user is not the content creator
    final isNotCreator = widget.channelId != null
        ? userController.currentUserId !=
              widget
                  .userId // Channel: check against content creator
        : userController.currentUserId !=
              widget.chatMessage?.user; // Chat: check against sender

    if (isNotCreator) {
      try {
        paymentController.currentItemId = itemId;

        // Navigate to BuyNowPaymentScreen before proceeding
        final shouldProceed = await context.pushNamed(
          AppRouteNames.buyNowPaymentScreen,
          extra: {
            'isFromDiscovery': true,
            'isChannel': true,
            'isFromPurchaseHistory': widget.isFromPurchaseHistory,
            'itemId': widget.itemId,
            'maxQuantity': itemData?.qtyRemaining?.toString(),
            'offlineFileName': widget.offlineFileName,
            'mediaUrl': widget.mediaUrl,
            'mediaTypeEnum': widget.mediaTypeEnum,
            'imageUrl': imageUrl,
            'imagePath': imagePath,
            'isIndependent': true,
            'chatMessage': widget.channelId == null ? widget.chatMessage : null,
            'channelMessage': widget.channelId != null
                ? widget.channelMessageModel
                : null,
            'discoveryModel':
                widget.discoveryModel ??
                DiscoveryModel(
                  id: widget.itemId,
                  title: widget.title,
                  description: widget.description,
                  qty: widget.qty,
                  price: widget.price,
                  remQty: widget.remQty,
                  type: widget.itemType,
                  dateCreated: widget.dateCreated,
                  royalties: widget.royalties.toString(),
                  isNsfm:
                      (widget.channelMessageModel?.item?.isNsfm ??
                          widget.chatMessage?.item?.isNsfm) ??
                      false,
                  stealth: widget.isStealth,
                ),
          },
        );

        if (shouldProceed != true) {
          // User cancelled or closed the screen
          return;
        }

        // Handle resell_item purchasing flow
        if (isResellItem) {
          await _handleResellItemPurchase(
            context,
            userController,
            paymentController,
          );
          return;
        }

        // final isGenerated = await paymentController.generatePaymentIntent(
        //   itemId: itemId,
        // );
        // // log("Hello Chat content sele 2: ${(isGenerated)}");

        // if (!isGenerated[0]) {
        //   toast(context, isGenerated[1]);
        //   return;
        // }

        // final status = await paymentController.makePayment(
        //   clientSecret: isGenerated[1],
        // );

        // if (!status[0]) {
        //   toast(context, "Payment initiation has been canceled.");
        //   return;
        // }

        if (context.mounted) {
          await openPopUp(context, const PaymentStatusPopup());

          // Refresh wallet balance after successful payment
          if (paymentController.paymentStatus ==
              paymentController.statusList[11]) {
            await userController.getUserWalletDetails();
          }

          if ((paymentController.paymentStatus ==
                  paymentController.statusList[11]) &&
              (widget.isPrivate! ||
                  widget.chatMessage?.chatId != null ||
                  userController.userOwnedItems.isEmpty)) {
            openPopUp(
              context,
              HideOwnedItem(
                itemId: itemId,
                imageUrl: imageUrl,
                imagePath: imagePath,
                isImage: isImage,
                mediaUrl:
                    "${itemData?.attachment?.path}${itemData?.attachment?.filename}",
              ),
            );
          }

          if (paymentController.paymentStatus ==
              paymentController.statusList[7]) {
            if (widget.channelId != null && widget.channelId!.isNotEmpty) {
              context.read<ChannelBloc>().add(
                FetchChannelMessages(channelId: widget.channelId!),
              );
            } else if (widget.chatId != null && widget.chatId!.isNotEmpty) {
              // messenger removed, blocMessenger to be used here
              // Provider.of<MessengerController>(context, listen: false)
              //     .fetchChatMessage(
              //   widget.chatId!,
              // );
            }
          }
        }

        paymentController.currentItemId = '';
      } catch (e) {
        log("$e -- buyingItem -- ItemTiles");
      }
    }
  }

  Future<void> _handleResellItemPurchase(
    BuildContext context,
    UserController userController,
    PaymentController paymentController,
  ) async {
    try {
      // Get resell item data
      final resellItemData = itemData;
      if (resellItemData == null) {
        toast(context, "Resell item data not found");
        return;
      }

      // Extract required data from resell item
      final originalItemId =
          resellItemData.itemId; // This is the original item ID
      final resellItemId = resellItemData.id; // This is the resell item ID
      final tokenId = resellItemData.tokenId;

      // Get buyer address
      final buyerAddress =
          userController.userData?.auth?.firstOrNull?.address ?? '';

      if (buyerAddress.isEmpty) {
        toast(context, "Buyer address not found");
        return;
      }

      // Create buyer signature using Web3Helper
      final web3Helper = Web3Helper();
      final buyerSignature = await web3Helper.createBuyerSignature(
        tokenId: tokenId,
        quantity: 1,
        buyerAddress: buyerAddress,
        isCollectible:
            true, // isCollectible is true for collectible resell creation
      );

      // Make API call to purchase resell item
      final buyResellResponse = await Api().dio.post(
        "/marketplaces/items/$originalItemId/resell/$resellItemId/pi",
        data: {"qty": 1, "buyer_signature": buyerSignature},
      );

      // Extract client secret from response
      final clientSecret = buyResellResponse.data["client_secret"];

      if (clientSecret == null) {
        toast(context, "Failed to get payment client secret");
        return;
      }

      // Make payment using the client secret
      final status = await paymentController.makePayment(
        clientSecret: clientSecret,
      );

      if (!status[0]) {
        toast(context, "Payment initiation has been canceled.");
        return;
      }

      if (context.mounted) {
        await openPopUp(context, const PaymentStatusPopup());

        // Refresh wallet balance after successful payment
        if (paymentController.paymentStatus ==
            paymentController.statusList[11]) {
          await userController.getUserWalletDetails();
        }

        // Handle successful payment
        if ((paymentController.paymentStatus ==
                paymentController.statusList[11]) &&
            (widget.isPrivate! ||
                widget.chatMessage?.chatId != null ||
                userController.userOwnedItems.isEmpty)) {
          // Get image details for HideOwnedItem popup
          String? imageUrl;
          String? imagePath;
          bool isImage = false;

          if (widget.isOwnChannel != null) {
            imageUrl =
                "${resellItemData.attachment?.path ?? ""}${resellItemData.attachment?.type == AppConstants.kImage ? (resellItemData.attachment?.filename ?? "") : (resellItemData.attachment?.thumbnail ?? "")}";
            imagePath = resellItemData.attachment?.type == AppConstants.kImage
                ? resellItemData.attachment?.offlineFileName
                : resellItemData.attachment?.offlineThumbnail;
            isImage = resellItemData.attachment?.type == AppConstants.kImage;
          }

          openPopUp(
            context,
            HideOwnedItem(
              itemId: resellItemId,
              imageUrl: imageUrl,
              imagePath: imagePath,
              isImage: isImage,
              mediaUrl:
                  "${resellItemData.attachment?.path}${resellItemData.attachment?.filename}",
            ),
          );
        }

        // Refresh channel messages if needed
        if (paymentController.paymentStatus ==
            paymentController.statusList[7]) {
          if (widget.channelId != null && widget.channelId!.isNotEmpty) {
            context.read<ChannelBloc>().add(
              FetchChannelMessages(channelId: widget.channelId!),
            );
          } else if (widget.chatId != null && widget.chatId!.isNotEmpty) {
            // messenger removed, blocMessenger to be used here
            // Provider.of<MessengerController>(context, listen: false)
            //     .fetchChatMessage(
            //   widget.chatId!,
            // );
          }
        }
      }

      paymentController.currentItemId = '';
    } catch (e) {
      log("$e -- buyingResellItem -- ContentTile");
      toast(context, "Failed to purchase resell item: $e");
    }
  }

  /// Calculates the top position for banners for channel popup card
  double _getBannerTopPosition(BoxConstraints constraints) {
    return slidingPreviewBannerPopupHeight(constraints.maxHeight);
  }

  /// Builds the video processing info banner for owned video content
  Widget _buildVideoProcessingBanner(BoxConstraints constraints) {
    // Check if this is video content
    final isVideo = widget.mediaTypeEnum == MediaTypeEnum.video;

    if (!isVideo) {
      return const SizedBox.shrink();
    }

    final isOwned = widget.isOwned || widget.isCreated;

    if (!isOwned) {
      return const SizedBox.shrink();
    }

    final attachmentId =
        widget.discoveryModel?.attachment?.id ??
        widget.channelMessageModel?.item?.attachment?.id ??
        widget.itemId;

    if (attachmentId == null || attachmentId.isEmpty) {
      return const SizedBox.shrink();
    }

    return Positioned(
      top: _getBannerTopPosition(constraints), // Responsive positioning
      right: 0,
      child: FutureBuilder<VideoProcessingStatus?>(
        future: VideoProcessingService().getProcessingStatus(attachmentId),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const SizedBox.shrink();
          }

          if (snapshot.hasError || !snapshot.hasData || snapshot.data == null) {
            return const SizedBox.shrink();
          }

          final status = snapshot.data!;

          if (status.isFullVideoReady) {
            return const SizedBox.shrink();
          }

          return VideoProcessingInfoBanner(
            processingStatus: status.overallStatus,
            onTap: () {
              log(
                '🎬 ChannelPopupCard: Video processing banner tapped - Status: ${status.overallStatus}, Progress: ${status.progress}%',
              );
            },
          );
        },
      ),
    );
  }

  Widget _buildVideoProcessingOverlay() {
    final isVideo = widget.mediaTypeEnum == MediaTypeEnum.video;

    if (!isVideo) {
      return const SizedBox.shrink();
    }

    final isOwned = widget.isOwned || widget.isCreated;

    if (!isOwned) {
      return const SizedBox.shrink();
    }

    final attachmentId =
        widget.discoveryModel?.attachment?.id ??
        widget.channelMessageModel?.item?.attachment?.id ??
        widget.itemId;

    if (attachmentId == null || attachmentId.isEmpty) {
      return const SizedBox.shrink();
    }

    return FutureBuilder<VideoProcessingStatus?>(
      future: VideoProcessingService().getProcessingStatus(attachmentId),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const SizedBox.shrink();
        }

        if (snapshot.hasError || !snapshot.hasData || snapshot.data == null) {
          return const SizedBox.shrink();
        }

        final status = snapshot.data!;

        if (status.isFullVideoReady) {
          return const SizedBox.shrink();
        }

        final TextSpan textSpan = TextSpan(
          text: widget.description,
          style: const TextStyle(fontWeight: FontWeight.w500, fontSize: 14),
        );
        final TextPainter textPainter = TextPainter(
          text: textSpan,
          textDirection: TextDirection.ltr,
          maxLines: null,
        )..layout(maxWidth: MediaQuery.of(context).size.width - 80);

        double textHeight = textPainter.height;
        double minHeight = 60;
        double maxHeight = MediaQuery.of(context).size.height / 7;
        double constrainedHeight = textHeight < minHeight
            ? minHeight
            : (textHeight > maxHeight ? maxHeight : textHeight);
        double descriptionHeight = isImageExpanded ? 0 : constrainedHeight + 10;

        return LayoutBuilder(
          builder: (context, constraints) {
            final overlayHeight = constraints.maxHeight - descriptionHeight + 4;

            final clampedHeight = overlayHeight.clamp(
              0.0,
              constraints.maxHeight,
            );
            print('🎬 Overlay positioning:');
            print('  - Total height: ${constraints.maxHeight}');
            print('  - Description height: $descriptionHeight');
            print('  - Calculated overlay height: $overlayHeight');
            print('  - Clamped overlay height: $clampedHeight');
            print('  - isImageExpanded: $isImageExpanded');
            print('  - Text height: $textHeight');
            print('  - Constrained height: $constrainedHeight');

            return Align(
              alignment: Alignment.topCenter,
              child: SizedBox(
                width: double.infinity,
                height: overlayHeight.clamp(0.0, constraints.maxHeight),
                child: VideoProcessingOverlay(
                  isImageExpanded: isImageExpanded,
                  onExpandToggle: () {
                    toggleImageExpanded();
                    print(
                      'Toggle image expanded - isImageExpanded: $isImageExpanded',
                    );
                  },
                  onUserInteraction: () {
                    print(
                      '🎬 VideoProcessingOverlay: User interaction detected',
                    );
                  },
                ),
              ),
            );
          },
        );
      },
    );
  }

  Future<bool> _shouldBlockVideoPlayback() async {
    final isVideo = widget.mediaTypeEnum == MediaTypeEnum.video;
    if (!isVideo) return false;

    final isOwned = widget.isOwned || widget.isCreated;
    if (!isOwned) return false;

    final attachmentId =
        widget.discoveryModel?.attachment?.id ??
        widget.channelMessageModel?.item?.attachment?.id ??
        widget.itemId;

    if (attachmentId == null || attachmentId.isEmpty) return false;

    try {
      final status = await VideoProcessingService().getProcessingStatus(
        attachmentId,
      );
      if (status == null) return false;

      final shouldBlock = !status.isFullVideoReady;
      log(
        '🎬 ChannelPopupCard: Video playback blocked due to processing: $shouldBlock (Full video ready: ${status.isFullVideoReady})',
      );
      return shouldBlock;
    } catch (e) {
      log('🎬 ChannelPopupCard: Error checking video processing status: $e');
      return false;
    }
  }
}

class _BuildDownloadProgressOverlay extends StatelessWidget {
  const _BuildDownloadProgressOverlay({super.key, required this.widget});

  final ChannelPopupCard widget;

  @override
  Widget build(BuildContext context) {
    return Consumer2<DownloadQueueController, ChannelPopupController>(
      builder: (context, downloadController, popupController, _) {
        final String itemId = widget.itemId ?? '';
        final bool isDownloading = downloadController.isItemDownloading(itemId);

        if (!isDownloading || popupController.isAnyPopupVisible) {
          return const SizedBox.shrink();
        }

        return Positioned.fill(
          child: Container(
            color: Colors.black.withOpacity(0.7),
            child: Center(
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  SizedBox(
                    width: 80,
                    height: 80,
                    child: Stack(
                      alignment: Alignment.center,
                      children: [
                        const SizedBox(
                          height: 45,
                          width: 45,
                          child: CircularProgressIndicator(
                            strokeWidth: 3,
                            color: AppColors.mediumGrey,
                          ),
                        ),
                        InkWell(
                          onTap: () =>
                              downloadController.cancelDownload(itemId),
                          child: const Stack(
                            alignment: Alignment.center,
                            children: [
                              SizedBox(
                                height: 45,
                                width: 45,
                                child: CircularProgressIndicator(
                                  strokeWidth: 3,
                                  color: AppColors.mediumGrey,
                                ),
                              ),
                              Icon(
                                Icons.close_rounded,
                                size: 30,
                                color: AppColors.mediumGrey,
                              ),
                            ],
                          ),
                        ),
                      ],
                    ),
                  ),
                  const SizedBox(height: 16),
                ],
              ),
            ),
          ),
        );
      },
    );
  }
}

class _RemainingQuantity extends StatelessWidget {
  const _RemainingQuantity({super.key, required this.widget});

  final ChannelPopupCard widget;

  @override
  Widget build(BuildContext context) {
    return Positioned(
      left: 11,
      top: 11,
      child: Container(
        height: 30,
        padding: const EdgeInsets.symmetric(horizontal: 10),
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(20),
          color: const Color(0xff000000).withOpacity(0.30),
        ),
        child: Center(
          child: Text(
            "${widget.remQty}/${widget.qty}",
            style: const TextStyle(
              color: Colors.white,
              fontSize: 13,
              fontWeight: FontWeight.w500,
            ),
          ),
        ),
      ),
    );
  }
}

class SoldOutQverlay extends StatelessWidget {
  const SoldOutQverlay({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Text(
        getTranslated('SOLD OUT!', context)!,
        style: const TextStyle(
          fontSize: 40,
          color: Colors.white,
          fontWeight: FontWeight.bold,
          letterSpacing: 1.5,
          shadows: [
            Shadow(
              offset: Offset(1.0, 1.0),
              blurRadius: 3.0,
              color: Color.fromARGB(255, 0, 0, 0),
            ),
          ],
        ),
      ),
    );
  }
}

class OwnedOuantityBadge extends StatelessWidget {
  final int ownedQuantity;
  final int qty;
  final bool fromOwnedItems;
  final int remQty;

  const OwnedOuantityBadge({
    super.key,
    required this.ownedQuantity,
    required this.qty,
    required this.fromOwnedItems,
    required this.remQty,
  });

  @override
  Widget build(BuildContext context) {
    return Positioned(
      left: 11,
      top: 11,
      child: ownedQuantity == 1
          ? const SizedBox.shrink()
          : Container(
              height: 30,
              padding: EdgeInsets.symmetric(
                horizontal:
                    ((qty >= 1 && qty <= 9) ||
                        (ownedQuantity >= 1 && ownedQuantity <= 9))
                    ? 0
                    : 15,
              ),
              width:
                  ((qty >= 1 && qty <= 9) ||
                      (ownedQuantity >= 1 && ownedQuantity <= 9))
                  ? 30
                  : null,
              decoration: BoxDecoration(
                borderRadius: BorderRadius.circular(30),
                color: const Color(0xff000000).withOpacity(0.30),
              ),
              child: Center(
                child: Text(
                  fromOwnedItems ? "$ownedQuantity" : "$remQty/$qty",
                  style: const TextStyle(
                    color: Colors.white,
                    fontWeight: FontWeight.w500,
                    fontSize: 13,
                  ),
                ),
              ),
            ),
    );
  }
}


```
